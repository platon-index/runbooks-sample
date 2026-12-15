# 【案件】サンプルWebシステム 構築手順書

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 案件名 | サンプルWebシステム（ダミー） |
| 作業者 | （記入） |
| 作業予定日 | （記入） |
| OS | Oracle Linux 9 |
| パラメータ | [パラメータシート](parameters.md) |

## サーバー構成

```mermaid
flowchart LR
    U[利用者] --> W1[web01<br>Apache]
    U --> W2[web02<br>Nginx]
    W1 --> A1[ap01<br>Tomcat]
    W2 --> A1
    W1 -. ログ転送 .-> LOG[(ログ集約サーバー)]
    W2 -. ログ転送 .-> LOG
    Z[Zabbixサーバー] -. 監視 .-> W1
    Z -. 監視 .-> W2
    Z -. 監視 .-> A1
```

| ホスト名 | 役割 | ミドルウェア |
|---|---|---|
| web01 | Webサーバー | Apache、Fluentd、Zabbixエージェント |
| web02 | Webサーバー | Nginx、Fluentd、Zabbixエージェント |
| ap01 | APサーバー | Tomcat、Zabbixエージェント |

> 作業はチェックを付けながら進めます。実施したら `- [ ]` を `- [x]` に変えてコミットしてください。

---

## ap01（APサーバー）

先にAPサーバーを作り、Webサーバーからの転送先を用意しておきます。

- [ ] 1. [OS初期設定](../../parts/os/ol9-initial-setup.md)
- [ ] 2. [Tomcat導入](../../parts/ap/tomcat.md)
- [ ] 3. [Zabbixエージェント導入](../../parts/monitoring/zabbix-agent.md)

## web01（Webサーバー：Apache）

- [ ] 1. [OS初期設定](../../parts/os/ol9-initial-setup.md)
- [ ] 2. [Apache導入](../../parts/web/apache.md)（リバースプロキシ先：ap01）
- [ ] 3. [Fluentd導入](../../parts/log/fluentd.md)（収集ログ：`/var/log/httpd/access_log`）
- [ ] 4. [Zabbixエージェント導入](../../parts/monitoring/zabbix-agent.md)

## web02（Webサーバー：Nginx）

- [ ] 1. [OS初期設定](../../parts/os/ol9-initial-setup.md)
- [ ] 2. [Nginx導入](../../parts/web/nginx.md)（リバースプロキシ先：ap01）
- [ ] 3. [Fluentd導入](../../parts/log/fluentd.md)（収集ログ：`/var/log/nginx/access.log`）
- [ ] 4. [Zabbixエージェント導入](../../parts/monitoring/zabbix-agent.md)

---

## 全体確認

- [ ] web01 経由でアプリが表示される：`curl -I http://<web01のIP>/`
- [ ] web02 経由でアプリが表示される：`curl -I http://<web02のIP>/`
- [ ] ログ集約サーバーに web01 / web02 のアクセスログが届いている
- [ ] Zabbixの画面で、3台すべての「ZBX」アイコンが緑になっている

## 使用した部品の版

| 部品 | 版 |
|---|---|
| OS初期設定 | v1.0 |
| Apache導入 | v1.0 |
| Nginx導入 | v1.0 |
| Tomcat導入 | v1.0 |
| Fluentd導入 | v1.0 |
| Zabbixエージェント導入 | v1.0 |

## 作業記録・特記事項

（作業中に起きたこと、手順と違う対応をした箇所を書く）
