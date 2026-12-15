# 【部品】Fluentd（fluent-package）導入

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約20分 |
| 前提 | [OS初期設定](../os/ol9-initial-setup.md) と、Webサーバー（[Apache](../web/apache.md) または [Nginx](../web/nginx.md)）の導入が完了していること |
| 使う変数 | `<ACCESS_LOG_PATH>` `<LOG_AGGREGATOR_IP>` `<HOSTNAME>` |

> 💡 旧称 td-agent は、現在 **fluent-package** という名前で提供されています。
> 本手順はLTS版を使います。インストール用スクリプトのURLは、実施前に [Fluentd公式ドキュメント](https://docs.fluentd.org/installation) で確認してください。

---

## 1. インストールする

```bash
curl -fsSL https://fluentd.cdn.cncf.io/sh/install-redhat-fluent-package5-lts.sh | sh
```

**確認**

```bash
rpm -q fluent-package
```

**期待する結果**：`fluent-package-5.x.x-...` と表示される

## 2. ログファイルを読めるように権限を付ける

Fluentdは `_fluentd` ユーザーで動きます。アクセスログのディレクトリは root しか読めないため、ACLで読み取り権限を追加します。

```bash
LOG_DIR=$(dirname <ACCESS_LOG_PATH>)
sudo setfacl -m u:_fluentd:rx ${LOG_DIR}
sudo setfacl -m u:_fluentd:r <ACCESS_LOG_PATH>
sudo setfacl -d -m u:_fluentd:r ${LOG_DIR}
```

> 💡 最後の `-d` はデフォルトACLです。ログローテーションで新しく作られるファイルにも権限が付きます。

**確認**

```bash
sudo -u _fluentd head -n 1 <ACCESS_LOG_PATH>
```

**期待する結果**：ログが1行表示される（`Permission denied` にならない）

## 3. 設定ファイルを作る

```bash
sudo cp -p /etc/fluent/fluentd.conf /etc/fluent/fluentd.conf.$(date +%Y%m%d)
sudo vi /etc/fluent/fluentd.conf
```

```text
<source>
  @type tail
  path <ACCESS_LOG_PATH>
  pos_file /var/log/fluent/access.pos
  tag web.access.<HOSTNAME>
  <parse>
    @type none
  </parse>
</source>

<match web.access.**>
  @type forward
  <server>
    host <LOG_AGGREGATOR_IP>
    port 24224
  </server>
  <buffer>
    flush_interval 10s
  </buffer>
</match>
```

## 4. 設定ファイルの文法をチェックする

```bash
sudo /opt/fluent/bin/fluentd --dry-run -c /etc/fluent/fluentd.conf
```

**期待する結果**：エラーが出ずに `finished dry run mode` と表示される

## 5. 起動して自動起動を有効にする

```bash
sudo systemctl enable --now fluentd
```

**確認**

```bash
systemctl is-active fluentd
sudo tail -n 20 /var/log/fluent/fluentd.log
```

**期待する結果**：`active` と表示され、ログに `[error]` が出ていない

## 6. 転送されているか確認する

Webサーバーにアクセスしてログを1行出します。

```bash
curl -s -o /dev/null http://localhost/
```

**期待する結果**：ログ集約サーバー（`<LOG_AGGREGATOR_IP>`）側で、`web.access.<HOSTNAME>` のログを受信している

---

## 切り戻し

```bash
sudo systemctl disable --now fluentd
sudo cp -p /etc/fluent/fluentd.conf.YYYYMMDD /etc/fluent/fluentd.conf
sudo setfacl -x u:_fluentd $(dirname <ACCESS_LOG_PATH>)
sudo setfacl -d -x u:_fluentd $(dirname <ACCESS_LOG_PATH>)
sudo dnf remove -y fluent-package
```

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
