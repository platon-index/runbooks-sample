# 【部品】Zabbixエージェント導入

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約15分 |
| 前提 | [OS初期設定](../os/ol9-initial-setup.md) が完了していること。Zabbixサーバーが構築済みであること |
| 使う変数 | `<ZABBIX_VERSION>` `<ZABBIX_SERVER_IP>` `<HOSTNAME>` |

> 💡 リポジトリ登録用RPMのURLは、実施前に [Zabbix公式ダウンロードページ](https://www.zabbix.com/download) で
> 「バージョン：`<ZABBIX_VERSION>`、OS：Oracle Linux 9、コンポーネント：Agent」を選んで確認してください。

---

## 1. EPELからZabbixが入らないようにする

EPELリポジトリを使っている環境では、EPEL側のZabbixと競合します。EPELを使っていない場合は飛ばしてください。

```bash
sudo vi /etc/yum.repos.d/oracle-epel-ol9.repo
```

`[ol9_developer_EPEL]` セクションに次の1行を追加します。

```text
excludepkgs=zabbix*
```

## 2. Zabbixのリポジトリを登録する

```bash
sudo rpm -Uvh <公式ページで確認したzabbix-releaseのURL>
sudo dnf clean all
```

**確認**

```bash
dnf repolist | grep -i zabbix
```

**期待する結果**：`zabbix` リポジトリが表示される

## 3. インストールする

```bash
sudo dnf install -y zabbix-agent
```

**確認**

```bash
zabbix_agentd -V | head -n 1
```

**期待する結果**：`zabbix_agentd (daemon) (Zabbix) 7.0.x`

## 4. 設定を変更する

```bash
sudo cp -p /etc/zabbix/zabbix_agentd.conf /etc/zabbix/zabbix_agentd.conf.$(date +%Y%m%d)
sudo vi /etc/zabbix/zabbix_agentd.conf
```

次の3項目を変更します。

| 項目 | 変更後 |
|---|---|
| `Server` | `<ZABBIX_SERVER_IP>` |
| `ServerActive` | `<ZABBIX_SERVER_IP>` |
| `Hostname` | `<HOSTNAME>` |

**確認**

```bash
grep -E '^(Server|ServerActive|Hostname)=' /etc/zabbix/zabbix_agentd.conf
```

**期待する結果**：

```text
Server=10.0.10.10
ServerActive=10.0.10.10
Hostname=web01
```

> ❗ `Hostname` は、Zabbixの画面に登録するホスト名と完全に一致させる

## 5. 起動して自動起動を有効にする

```bash
sudo systemctl enable --now zabbix-agent
```

**確認**

```bash
systemctl is-active zabbix-agent
sudo tail -n 20 /var/log/zabbix/zabbix_agentd.log
```

**期待する結果**：`active` と表示され、ログにエラーが出ていない

## 6. ファイアウォールで10050番を許可する

Zabbixサーバーからの通信だけを許可します。

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="<ZABBIX_SERVER_IP>" port port="10050" protocol="tcp" accept'
sudo firewall-cmd --reload
```

## 7. Zabbixサーバーから疎通を確認する

**Zabbixサーバー側で** 実行します。

```bash
zabbix_get -s <このサーバーのIP> -k agent.ping
```

**期待する結果**：`1`

## 8. Zabbixの画面にホストを登録する

1. 「データ収集」→「ホスト」→「ホストの作成」
2. ホスト名に `<HOSTNAME>` を入力
3. テンプレートに `Linux by Zabbix agent` を追加
4. インターフェースに「エージェント」を追加し、このサーバーのIPを入力

**期待する結果**：数分後、ホスト一覧の「ZBX」アイコンが緑になる

---

## 切り戻し

```bash
sudo systemctl disable --now zabbix-agent
sudo firewall-cmd --permanent --remove-rich-rule='rule family="ipv4" source address="<ZABBIX_SERVER_IP>" port port="10050" protocol="tcp" accept'
sudo firewall-cmd --reload
sudo dnf remove -y zabbix-agent
```

Zabbixの画面からも該当ホストを削除します。

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
