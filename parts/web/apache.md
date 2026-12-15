# 【部品】Apache（httpd）導入

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約20分 |
| 前提 | [OS初期設定](../os/ol9-initial-setup.md) が完了していること |
| 使う変数 | `<BACKEND_HOST>` `<BACKEND_PORT>` |
| 関連 | 同じ役割の部品：[Nginx導入](nginx.md) |

---

## 1. インストールする

```bash
sudo dnf install -y httpd
```

**確認**

```bash
httpd -v
```

**期待する結果**：`Server version: Apache/2.4.xx` と表示される

## 2. バージョン情報を隠す設定を入れる

```bash
sudo vi /etc/httpd/conf.d/security.conf
```

```apache
ServerTokens Prod
ServerSignature Off
TraceEnable Off
```

## 3. リバースプロキシを設定する

Tomcat（APサーバー）へ転送する設定を作ります。

```bash
sudo vi /etc/httpd/conf.d/proxy-app.conf
```

```apache
<VirtualHost *:80>
    ProxyPreserveHost On
    ProxyPass        / http://<BACKEND_HOST>:<BACKEND_PORT>/
    ProxyPassReverse / http://<BACKEND_HOST>:<BACKEND_PORT>/
</VirtualHost>
```

SELinuxが有効なので、httpdから外部への通信を許可します。

```bash
sudo setsebool -P httpd_can_network_connect on
```

**確認**

```bash
getsebool httpd_can_network_connect
```

**期待する結果**：`httpd_can_network_connect --> on`

## 4. 設定ファイルの文法をチェックする

```bash
sudo apachectl configtest
```

**期待する結果**：`Syntax OK`

> ❗ `Syntax OK` 以外が出たら、次の手順に進まず設定を見直す

## 5. 起動して自動起動を有効にする

```bash
sudo systemctl enable --now httpd
```

**確認**

```bash
systemctl is-active httpd
systemctl is-enabled httpd
```

**期待する結果**：`active` と `enabled`

## 6. ファイアウォールでHTTPを許可する

```bash
sudo firewall-cmd --permanent --add-service=http
sudo firewall-cmd --reload
```

**確認**

```bash
sudo firewall-cmd --list-services
```

**期待する結果**：`http` が含まれている

## 7. 動作を確認する

```bash
curl -I http://localhost/
```

**期待する結果**：

- `HTTP/1.1 200` が返る（Tomcat側のアプリが応答している）
- `Server: Apache` だけが表示され、バージョン番号が出ていない

---

## 切り戻し

```bash
sudo systemctl disable --now httpd
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
sudo setsebool -P httpd_can_network_connect off
sudo dnf remove -y httpd
```

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
