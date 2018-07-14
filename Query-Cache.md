## Preface

(前言：)

一直一来，有两种方式对MySQL的结果进行缓存：  
 - 启用MySQL Query Cache：它是内置在MySQL Server自身的，没有额外的依赖性。但在某些对写操作比较敏感、要求较高的环境下，它可能会出现瓶颈，因为缓存数据可能是过期无效数据。  
 - 使用外部缓存：使用外部缓存的方式很多，弹性也很大。但使用外部缓存的同时，应用程序可能需要做很多修改，以及很多逻辑上的修改，因为应用程序必须同时连接到缓存系统和数据库系统，同时还要负责更新缓存数据。(译注：换句话说，使用外部缓存系统，需要考虑缓存策略，包括一致性、实时性等。任何时候，分布式缓存系统都是非常复杂的，要做多方面的权衡和折中)

但是外部缓存非常难，它要求开发人员不断努力克服各种可能情况，而且使用外部缓存的话，DBA会失去对MySQL流量的流程控制。

## Caching on the wire

ProxySQL为查询缓存引入了一种新的模式。根据配置(详见下文)，结果集将缓存在XXXXX上(译注：on the wire不知道怎么翻译，可以将其理解为中间路线上，即缓存在ProxySQL)，当执行查询时，首先将结果集缓存，并将结果返回给应用程序。如果再次执行相同的查询，将直接取出缓存数据返回给应用程序。

一个非常常见的场景，识别出那些引起数据库负载加重的非最优化`SELECT`语句，这些非最优化查询的结果应当被缓存个几秒钟。如果通过修改代码来实现，这一般需要较长时间(编码、构建、测试、部署)，在很多紧急场景下这很不适合。但由于ProxySQL的配置可完全由DBA控制，这时要启用缓存功能就无需开发人员对应用程序进行修改。这相当于将缓存控制授权给了DBA。

# Define traffic that needs to be cached

(定义需要缓存的查询)

要定义哪些查询的结果需要缓存，需要通过定义[查询规则](https://github.com/malongshuai/proxysql/wiki/Main-(runtime)#mysql_query_rules) 来匹配想要缓存的查询，然后在该匹配规则上设置`cache_ttl`字段即可。

在[查询规则](https://github.com/malongshuai/proxysql/wiki/Main-(runtime)#mysql_query_rules) 中，有很多种匹配查询的方式。对于我们需要的缓存功能而言，需要定义的是匹配标准和缓存时长。

### Caching example

(缓存示例)

要解释如何去配置缓存功能，最好的方式就是通过示例来说明。  
假设我们使用sysbench操作ProxySQL的一张很小的表：
```sh
$ sysbench --num-threads=16 --max-requests=0 --max-time=60 --test=oltp \
--mysql-user=msandbox --mysql-password=msandbox --mysql-db=sbtest --mysql-host=127.0.0.1 --mysql-port=6033 \
--oltp-table-size=10000 --oltp-read-only=on --db-ps-mode=disable --oltp-skip-trx=on \
--oltp-point-selects=100 --oltp-simple-ranges=1 --oltp-sum-ranges=1 --oltp-order-ranges=1 \
--oltp-distinct-ranges=1 run
```
结果为：
```sh
    read/write requests:                 380952 (6341.71 per sec.)
```

在ProxySQL管理接口上，我们可以查看`stats_mysql_query_digest`表的结果：
```sql
Admin> SELECT count_star,sum_time,hostgroup,digest,digest_text FROM stats_mysql_query_digest_reset ORDER BY sum_time DESC;
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
| count_star | sum_time  | hostgroup | digest             | digest_text                                                       |
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
| 366300     | 508306254 | 1         | 0xE8930CB2CC9E68D7 | SELECT c from sbtest where id=?                                   |
| 3663       | 6932505   | 1         | 0xB749413737FAF581 | SELECT DISTINCT c from sbtest where id between ? and ? order by c |
| 3663       | 6607248   | 1         | 0x78881FD58E5437B2 | SELECT c from sbtest where id between ? and ? order by c          |
| 3663       | 5534740   | 1         | 0x547C0EAF9BC36E91 | SELECT SUM(K) from sbtest where id between ? and ?                |
| 3663       | 5506153   | 1         | 0xDC1EE02F8CD8B09B | SELECT c from sbtest where id between ? and ?                     |
| 1          | 2372      | 1         | 0xD575B97BB01C8428 | SHOW TABLE STATUS LIKE ?                                          |
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
6 rows in set (0.00 sec)
```

毋庸置疑，绝大多数的执行时间都花在上面第一个`SELECT`语句上。

现在我们想要将这个语句的结果进行缓存，首先需要创建一个匹配规则。这里我们使用`digest`作为匹配标准，并设置缓存时长`cache_ttl`为2000毫秒。

```sql
Admin> INSERT INTO mysql_query_rules (rule_id,active,digest,cache_ttl,apply)
VALUES (5,1,'0xE8930CB2CC9E68D7',2000,1);
Query OK, 1 row affected (0.00 sec)

Admin> LOAD MYSQL QUERY RULES TO RUNTIME;SAVE MYSQL QUERY RULES TO DISK;
Query OK, 0 rows affected (0.00 sec)

Query OK, 0 rows affected (0.01 sec)
```

然后再测试：
```sh
$ sysbench --num-threads=16 --max-requests=0 --max-time=60 --test=oltp \
--mysql-user=msandbox --mysql-password=msandbox --mysql-db=sbtest --mysql-host=127.0.0.1 --mysql-port=6033 \
--oltp-table-size=10000 --oltp-read-only=on --db-ps-mode=disable --oltp-skip-trx=on \
--oltp-point-selects=100 --oltp-simple-ranges=1 --oltp-sum-ranges=1 --oltp-order-ranges=1 \
--oltp-distinct-ranges=1 run
```
结果为：
```sh
    read/write requests:                 1613248 (26873.58 per sec.)
```

不难看出这里的吞吐量已显著增加，因为有些查询的结果被缓存在ProxySQL上。

在ProxySQL的管理接口上，再去查看`stats_mysql_query_digest`表：
```sql
Admin> SELECT count_star,sum_time,hostgroup,digest,digest_text FROM stats_mysql_query_digest ORDER BY sum_time DESC;
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
| count_star | sum_time  | hostgroup | digest             | digest_text                                                       |
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
| 114715     | 119933775 | 1         | 0xE8930CB2CC9E68D7 | SELECT c from sbtest where id=?                                   |
| 6783       | 8244945   | 1         | 0xB749413737FAF581 | SELECT DISTINCT c from sbtest where id between ? and ? order by c |
| 6800       | 8081234   | 1         | 0x78881FD58E5437B2 | SELECT c from sbtest where id between ? and ? order by c          |
| 6877       | 7923794   | 1         | 0xDC1EE02F8CD8B09B | SELECT c from sbtest where id between ? and ?                     |
| 6840       | 7535059   | 1         | 0x547C0EAF9BC36E91 | SELECT SUM(K) from sbtest where id between ? and ?                |
| 1          | 2199      | 1         | 0xD575B97BB01C8428 | SHOW TABLE STATUS LIKE ?                                          |
| 8729       | 0         | -1        | 0xB749413737FAF581 | SELECT DISTINCT c from sbtest where id between ? and ? order by c |
| 8672       | 0         | -1        | 0x547C0EAF9BC36E91 | SELECT SUM(K) from sbtest where id between ? and ?                |
| 8712       | 0         | -1        | 0x78881FD58E5437B2 | SELECT c from sbtest where id between ? and ? order by c          |
| 8635       | 0         | -1        | 0xDC1EE02F8CD8B09B | SELECT c from sbtest where id between ? and ?                     |
| 1436485    | 0         | -1        | 0xE8930CB2CC9E68D7 | SELECT c from sbtest where id=?                                   |
+------------+-----------+-----------+--------------------+-------------------------------------------------------------------+
11 rows in set (0.00 sec)
```

注意：`hostgroup=-1`的规则代表命中了缓存，从缓存中取出数据返回给应用程序，没有将查询路由给后端主机组。

## Metrics

(缓存指标)

当前除了`stats_mysql_query_digest`中的`hostgroup=-1`，在`stats_mysql_global`中还有一些其它查询缓存指标。
```sql
Admin> SELECT * FROM stats_mysql_global WHERE Variable_Name LIKE 'Query_Cache%';
+--------------------------+----------------+
| Variable_Name            | Variable_Value |
+--------------------------+----------------+
| Query_Cache_Memory_bytes | 54133472       |
| Query_Cache_count_GET    | 1892409        |
| Query_Cache_count_GET_OK | 1699405        |
| Query_Cache_count_SET    | 193004         |
| Query_Cache_bytes_IN     | 24323669       |
| Query_Cache_bytes_OUT    | 135396517      |
| Query_Cache_Purged       | 185323         |
| Query_Cache_Entries      | 7681           |
+--------------------------+----------------+
8 rows in set (0.00 sec)
```

各变量的意义如下：  
* `Query_Cache_Memory_bytes`：查询结果集已成功缓存在内存中的总大小，不包含那些元数据；  
* `Query_Cache_count_GET`：从查询缓存中取数据的请求总次数(GET requests)；  
* `Query_Cache_count_GET_OK`：成功从缓存中GET到缓存的请求总次数(即命中缓存且缓存未过期)；  
* `Query_Cache_count_SET`：缓存到查询缓存中的结果集总数(译注：即有多少个查询的结果集进行了缓存)；  
* `Query_Cache_bytes_IN`：写入到查询缓存的总数据量；  
* `Query_Cache_bytes_OUT`：从查询缓存中取出的总数据量；  
* `Query_Cache_Purged`：从缓存中移除(purged)的缓存结果集(缓存记录)数量；  
* `Query_Cache_Entries`：当前查询缓存中还有多少个缓存记录。  

## Query Cache tuning

(查询缓存调优)

目前，只能对查询缓存所占用的总内存大小进行调优，相关的变量为`mysql_query_cache_size_MB`：
```sql
mysql> SHOW VARIABLES LIKE 'mysql-query_cache%';
+---------------------------+-------+
| Variable_name             | Value |
+---------------------------+-------+
| mysql-query_cache_size_MB | 256   |
+---------------------------+-------+
```

**注意事项：**当前`mysql_query_cache_size_MB`不会对缓存占用空间大小进行硬限制，它只是purge线程的一个参数。

修改该变量后，将其加载到RUNTIME使其生效：
```sql
mysql> SET mysql-query_cache_size_MB=128; LOAD MYSQL VARIABLES TO RUNTIME;
Query OK, 1 row affected (0.00 sec)

Query OK, 0 rows affected (0.00 sec)
```

有一个变量`mysql-threshold_resultset_size`，它定义了ProxySQL将结果集发送给客户端之前能buffer的最大数据量。它和查询缓存(query cache)没有直接的关联关系，但它会影响查询缓存的行为：  
- 如果该变量设置的太小，将在从后端检索结果集失败时阻止重试查询。  
- 如果该变量设置的太大，将可能增加内存占用，因为ProxySQL将可能会buffer更多数据。  

由于`mysql-threshold_resultset_size`定义了允许buffer的最大结果集数据量，它同样也定义了放入到查询缓存中的最大结果集数据量。

(译注：  
1. 注意这里的buffer和query cache。这里的buffer是操作系统以及TCP协议栈在发送数据前使用的buffer，数据发送出去后里面就空了。而query cache是ProxySQL专门划分出用来缓存结果集的一片内存空间，从中GET缓存数据后不会消失，而是在过期后等待purge线程进行移除；  
2. 变量`mysql-threshold_resultset_size`定义的是发送结果集出去之前单个结果集的最大数据量。也就是说，如果这个查询返回的结果太大，它会从后端不断接收(即recv())数据填充到recv buffer中，直到buffer达到了这个阈值，然后会发送给客户端，再recv一段数据，达到阈值后又发送出去，直到所有查询结果都接收完。所以，这个变量变相地影响了存储到query cache中关于该查询结果集的缓存数据量，如果这个查询需要多次接收后端结果，那么这个查询的缓存记录将不断重复，根据ProxySQL的缓存机制，key相同的缓存记录会被移到purge队列中等待清除。换句话说，除了第一部分数据被缓存，其它的数据都没有被缓存，所以该结果的缓存数据不完整(个人理解，如错误，请指出)。
)

## Implementation details

(实现细节)

查询缓存的每个记录都有以下几个元数据进行关联：  
* `key`：唯一标识每个查询缓存记录的id，它是一个根据username、schemaname和查询语句本身进行hash的结果。将它们结合起来做hash运算，可以保证用户只会访问到它自己的、指定schema的结果集。  
* `value`：代表的是实际被缓存的结果集。  
* `length`：缓存结果集的长度。   
* `expire_ms`：定义缓存结果集还有多久就过期。  
* `access_ms`：记录最后一次访问该缓存结果集的时间。  
* `ref_count`：当前正被使用该缓存结果集的数量计数器。

##### GET calls

(GET调用)

每当成功发起`GET`调用后，为了提高性能，都会在增加一个引用指针、释放锁之后再去拷贝缓存结果集。当拷贝完成后，引用计数器(`ref_count`)减一。这可用保证当缓存记录正被使用时不会被删除。

当`GET`调用发现缓存记录已过期，会将它移入到purge队列中等待purge线程的清理。

##### SET calls

(SET调用)

`SET`调用永远不会失败，即使已经缓存的数据量达到了`mysql_query_cache_size_MB`。如果缓存记录的key相同，新的缓存将移到purge队列中。(个人疑问：是新的那部分被移走还是已缓存的那部分被移走)

## Purging thread

(purge线程)

purge线程用来移除查询缓存中的记录。有了后台的purge线程，就不需要ProxySQL的MySQL线程来维护查询缓存，所以提高了性能。  

这也是为什么即使已缓存数据量已达到了`mysql-query_cache_size_MB`的阈值，`SET`调用也永不失败的原因：这不是MySQL线程的工作，而是purge线程需要考虑的问题。

purge线程不仅负责清除purge队列中的缓存记录，还负责定期扫描查询缓存，以找出过期记录。  

处于优化的原因，如果当前已缓存的数据量低于`mysql_query_cache_size_MB`的3%，pruge线程将不执行任何清除动作。

### Limitations

(局限性)

目前查询缓存有一些局限性，有些很容易实现，有些则不太容易实现。无法定义优先级列表：优先级只能基于用户请求进行定义。

(译注：以下是原文：
There are currently multiple known limitations in Query Cache.  
Some are simple to implement, other less.  
There is not a defined priority list: and priorites will be defined based on user requests.)

当前已知的局限性：  
* 当前只能通过`cache_ttl`定义缓存记录是否有效。  
* 没有任何命令可用一次性清空整个查询缓存空间。  
* `mysql-query_cache_size_MB`没有实现硬限制功能，仅仅只是触发purge线程清里那些已过期的缓存记录。  
* 尽管记录了`access_ms`，但当已缓存量达到`mysql-query_cache_size_MB`时不会作为过期指标(译注：可能想要实现的目的是，根据LRU算法清除那些最近没使用的缓存记录)。  
* Prepared语句不会进行缓存。