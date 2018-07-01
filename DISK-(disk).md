`disk` schema 用于将配置持久化到磁盘上。配置持久化后，下次重启ProxySQL时就会读取这些已被持久化的配置。

## `disk`中的表

```mysql
Admin> SHOW TABLES FROM disk;
+------------------------------+
| tables                       |
+------------------------------+
| mysql_servers                |
| mysql_users                  |
| mysql_replication_hostgroups |
| mysql_query_rules            |
| global_variables             |
| mysql_collations             |
| scheduler                    |
+------------------------------+
7 rows in set (0.00 sec)
```

这些表完全对应于[内存数据库中的表]((./Tables-in-main-database-(config)))，只不过在ProxySQL重启或崩溃时，内存中的这些表会丢失，而磁盘数据库中的这些表不会丢失。