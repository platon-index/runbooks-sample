# 【部品】Oracle Linux 9 初期設定

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約20分 |
| 前提 | OSがインストール済みで、rootまたはsudo可能なユーザーでSSHログインできること |
| 使う変数 | `<HOSTNAME>` `<TIMEZONE>` `<ADMIN_USER>` `<NTP_SERVER>` |

---

## 1. OSのバージョンを確認する

```bash
cat /etc/oracle-release
```

**期待する結果**：`Oracle Linux Server release 9.x` と表示される

## 2. パッケージを最新にする

```bash
sudo dnf update -y
```

**期待する結果**：最後に `Complete!` と表示される

カーネルが更新されたら再起動します。

```bash
sudo dnf needs-restarting -r || sudo reboot
```

## 3. ホスト名を設定する

```bash
sudo hostnamectl set-hostname <HOSTNAME>
```

**確認**

```bash
hostnamectl --static
```

**期待する結果**：`<HOSTNAME>` が表示される

## 4. タイムゾーンを設定する

```bash
sudo timedatectl set-timezone <TIMEZONE>
```

**確認**

```bash
timedatectl | grep "Time zone"
```

**期待する結果**：`Time zone: Asia/Tokyo (JST, +0900)`

## 5. 時刻同期（chrony）を設定する

設定ファイルをバックアップしてから編集します。

```bash
sudo cp -p /etc/chrony.conf /etc/chrony.conf.$(date +%Y%m%d)
sudo vi /etc/chrony.conf
```

既存の `pool` 行または `server` 行をコメントアウトし、次の1行を追加します。

```text
server <NTP_SERVER> iburst
```

```bash
sudo systemctl restart chronyd
sudo systemctl enable chronyd
```

**確認**

```bash
chronyc sources
```

**期待する結果**：`<NTP_SERVER>` の行の先頭が `^*` になっている（同期済み）

## 6. 管理ユーザーを作成する

```bash
sudo useradd -m <ADMIN_USER>
sudo passwd <ADMIN_USER>
sudo usermod -aG wheel <ADMIN_USER>
```

**確認**

```bash
id <ADMIN_USER>
```

**期待する結果**：`groups=` に `wheel` が含まれている

## 7. SELinuxの状態を確認する

本手順書はSELinuxを **Enforcing（有効）のまま** 運用する前提です。

```bash
getenforce
```

**期待する結果**：`Enforcing`

## 8. firewalldの状態を確認する

```bash
sudo systemctl is-active firewalld
sudo firewall-cmd --list-all
```

**期待する結果**：`active` と表示され、`services:` に `ssh` が含まれている

---

## 切り戻し

| 手順 | 切り戻し方法 |
|---|---|
| 5. chrony | バックアップした `/etc/chrony.conf.YYYYMMDD` を戻して `systemctl restart chronyd` |
| 6. ユーザー作成 | `sudo userdel -r <ADMIN_USER>` |

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
