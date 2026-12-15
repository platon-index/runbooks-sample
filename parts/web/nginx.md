# 【部品】Nginx導入

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約20分 |
| 前提 | [OS初期設定](../os/ol9-initial-setup.md) が完了していること |
| 使う変数 | `<BACKEND_HOST>` `<BACKEND_PORT>` |
| 関連 | 同じ役割の部品：[Apache導入](apache.md) |

---

## 1. 使えるバージョンを確認する

Oracle Linux 9では、Nginxはモジュールストリームで複数のバージョンが提供されています。

```bash
sudo dnf module list nginx
```

案件で指定されたバージョンがある場合は、そのストリームを有効にします（例：1.24）。

```bash
sudo dnf module enable -y nginx:1.24
```

## 2. インストールする

```bash
sudo dnf install -y nginx
```

**確認**

```bash
nginx -v
```

**期待する結果**：`nginx version: nginx/1.xx.x` と表示される

## 3. リバースプロキシを設定する

```bash
sudo vi /etc/nginx/conf.d/proxy-app.conf
```

```nginx
server {
    listen 80 default_server;
    server_name _;

    server_tokens off;

    location / {
        proxy_pass http://<BACKEND_HOST>:<BACKEND_PORT>;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

> 💡 `/etc/nginx/nginx.conf` に最初から入っている `server { listen 80 default_server; ... }` ブロックと重複します。
> そちらの `default_server` を外すか、ブロックごとコメントアウトしてください。

SELinuxが有効なので、Nginxから外部への通信を許可します。

```bash
sudo setsebool -P httpd_can_network_connect on
```

## 4. 設定ファイルの文法をチェックする

```bash
sudo nginx -t
```

**期待する結果**：

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

> ❗ `successful` 以外が出たら、次の手順に進まず設定を見直す

## 5. 起動して自動起動を有効にする

```bash
sudo systemctl enable --now nginx
```

**確認**

```bash
systemctl is-active nginx
systemctl is-enabled nginx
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
- `Server: nginx` だけが表示され、バージョン番号が出ていない

---

## 切り戻し

```bash
sudo systemctl disable --now nginx
sudo firewall-cmd --permanent --remove-service=http
sudo firewall-cmd --reload
sudo setsebool -P httpd_can_network_connect off
sudo dnf remove -y nginx
```

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
