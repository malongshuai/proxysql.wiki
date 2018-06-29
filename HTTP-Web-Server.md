ProxySQL exports a lot of metrics, all visible in the `stats` schema and queryable using any client that uses the MySQL protocol.
This allows to ingest metrics into external monitoring tools, like Percona PMM, grafana, Severalnines ClusterControl, graphite, datadog, and others already existing or being under development.

Although we believe these monitoring tools are great and they are the right way to monitor ProxySQL, we often faced the issue that ProxySQL isn’t monitored while still being evaluated. This makes very difficult the troubleshooting of performance and behavior in such scenarios.
For this reason, ProxySQL version 1.4.4 introduces a new and experimental interface: a web UI to export some metrics.
This feature doesn't replace all the statistics already available through the Admin interface, but facilitate the troubleshooting while ProxySQL is still being evaluated and metrics are not collected into an external software.

This feature is not final yet, only few metrics are available, and it is subject to changes in future.

# Configure HTTP server

Currently there are only [2 variables](https://github.com/sysown/proxysql/wiki/Global-variables#admin-web-interface) related to HTTP servers:

* [admin-web_enabled](https://github.com/sysown/proxysql/wiki/Global-variables#admin-web_enabled) to either enable or disable the feature (disabled by default)
* [admin-web_port](https://github.com/sysown/proxysql/wiki/Global-variables#admin-web_port) to specify the listening port


HTTP server is currently disabled by default. To enable it is enough to configure `admin-web_enabled=true`. For example:

```sql
SET admin-web_enabled='true';
LOAD ADMIN VARIABLES TO RUNTIME;
```

Similarly, to disable it:  
```sql
SET admin-web_enabled='false';
LOAD ADMIN VARIABLES TO RUNTIME;
```

Once HTTP server is enabled, you can point your browser to port 6080, for example `http://127.0.0.1:6080` , and use [admin-stats_credentials](https://github.com/sysown/proxysql/wiki/Global-variables#admin-stats_credentials) to login.

![](http://proxysql.com/HTTP_server_img0.png)

Once you login, a dashboard with generic information is displayed:

![](http://proxysql.com/HTTP_server_img1.png)

From here, you can choose a category to get useful metrics.
The examples below show System statistics and MySQL Connections:

![](http://proxysql.com/HTTP_server_img2.png)
![](http://proxysql.com/HTTP_server_img3.png)


