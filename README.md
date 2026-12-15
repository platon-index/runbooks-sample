# サーバー構築 手順書ポータル（サンプル）

> ⚠️ これは手順書の**構成サンプル**です。ホスト名・IPアドレスはすべてダミーです。
> バージョンやダウンロードURLは、実施前に各公式サイトで最新のものを確認してください。

## 考え方

手順書を **「部品」** と **「案件」** に分けて管理します。

- **部品（parts/）**：OSやミドルウェアごとの導入手順。案件固有の値は書かず、`<HOSTNAME>` のような変数にしておく
- **案件（projects/）**：サーバー構成とパラメータシートを持ち、部品へのリンクを作業順に並べる

部品は複数の案件で使い回し、案件ごとに変わる値はパラメータシートにまとめます。

```mermaid
flowchart LR
    P[案件ページ<br>サンプルWebシステム] --> PS[パラメータシート]
    P --> W1[web01: Apache]
    P --> W2[web02: Nginx]
    P --> A1[ap01: Tomcat]
    W1 --> OS[OS初期設定]
    W1 --> AP[Apache導入]
    W1 --> FL[Fluentd導入]
    W1 --> ZB[Zabbixエージェント導入]
    W2 --> OS
    W2 --> NG[Nginx導入]
    W2 --> FL
    W2 --> ZB
    A1 --> OS
    A1 --> TC[Tomcat導入]
    A1 --> ZB
```

## 案件一覧

| 案件 | 構成 | 状態 |
|---|---|---|
| [サンプルWebシステム](projects/sample-web-system/README.md) | Apache / Nginx / Tomcat（OL9） | 構築中 |

## 部品一覧

| 分類 | 部品 | 対象 |
|---|---|---|
| OS | [Oracle Linux 9 初期設定](parts/os/ol9-initial-setup.md) | 全サーバー |
| Web | [Apache（httpd）導入](parts/web/apache.md) | Webサーバー |
| Web | [Nginx導入](parts/web/nginx.md) | Webサーバー |
| AP | [Tomcat導入](parts/ap/tomcat.md) | APサーバー |
| ログ | [Fluentd（fluent-package）導入](parts/log/fluentd.md) | ログ転送が必要なサーバー |
| 監視 | [Zabbixエージェント導入](parts/monitoring/zabbix-agent.md) | 全サーバー |

## 書き方ルール

- 新しい部品は [部品テンプレート](templates/part-template.md)、新しい案件は [案件テンプレート](templates/project-template.md) をコピーして作る
- 1つの手順には **「実行コマンド」「期待する結果」「確認コマンド」** をセットで書く
- 部品の中身を変えたら、部品ページの **改版履歴** に1行追記する
- 案件ページには、どの版の部品を使って構築したかを残す
