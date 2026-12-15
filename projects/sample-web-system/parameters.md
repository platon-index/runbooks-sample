# 【案件】サンプルWebシステム パラメータシート

[← 案件ページに戻る](README.md)

> 部品の手順書に出てくる `<変数名>` は、この表の値に置き換えて実行します。
> 値はすべてダミーです。

## サーバー共通

| 変数名 | 値 | 備考 |
|---|---|---|
| `<TIMEZONE>` | Asia/Tokyo | |
| `<ADMIN_USER>` | opsadmin | 作業用の管理ユーザー |
| `<NTP_SERVER>` | 169.254.169.254 | OCIのNTPサービス |
| `<ZABBIX_SERVER_IP>` | 10.0.10.10 | |
| `<ZABBIX_VERSION>` | 7.0 | LTS版 |
| `<LOG_AGGREGATOR_IP>` | 10.0.10.20 | Fluentdの転送先 |

## サーバー別

| 変数名 | web01 | web02 | ap01 |
|---|---|---|---|
| `<HOSTNAME>` | web01 | web02 | ap01 |
| `<IP_ADDRESS>` | 10.0.1.11 | 10.0.1.12 | 10.0.2.21 |
| Webサーバー | Apache | Nginx | － |
| `<BACKEND_HOST>` | 10.0.2.21 | 10.0.2.21 | － |
| `<BACKEND_PORT>` | 8080 | 8080 | － |
| `<ACCESS_LOG_PATH>` | /var/log/httpd/access_log | /var/log/nginx/access.log | － |

## Tomcat（ap01）

| 変数名 | 値 | 備考 |
|---|---|---|
| `<JAVA_PACKAGE>` | java-17-openjdk | |
| `<TOMCAT_VERSION>` | 10.1.xx | 実施前に最新のパッチ版を確認 |
| `<TOMCAT_HOME>` | /opt/tomcat | |
