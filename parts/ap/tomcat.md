# 【部品】Tomcat導入

[← ポータルに戻る](../../README.md)

| 項目 | 内容 |
|---|---|
| 版 | v1.0 |
| 対象OS | Oracle Linux 9 |
| 所要時間 | 約30分 |
| 前提 | [OS初期設定](../os/ol9-initial-setup.md) が完了していること。インターネット（dlcdn.apache.org）へ出られること |
| 使う変数 | `<JAVA_PACKAGE>` `<TOMCAT_VERSION>` `<TOMCAT_HOME>` |

> 💡 Oracle Linux 9の標準リポジトリにはTomcatのパッケージがないため、Apache公式のバイナリを使って導入します。

---

## 1. Javaをインストールする

```bash
sudo dnf install -y <JAVA_PACKAGE>
```

**確認**

```bash
java -version
```

**期待する結果**：`openjdk version "17.x.x"` と表示される

## 2. Tomcat用のユーザーを作る

```bash
sudo useradd -r -m -U -d <TOMCAT_HOME> -s /sbin/nologin tomcat
```

**確認**

```bash
id tomcat
```

## 3. ダウンロードして改ざんがないか確認する

```bash
cd /tmp
VER=<TOMCAT_VERSION>
curl -O https://dlcdn.apache.org/tomcat/tomcat-10/v${VER}/bin/apache-tomcat-${VER}.tar.gz
curl -O https://dlcdn.apache.org/tomcat/tomcat-10/v${VER}/bin/apache-tomcat-${VER}.tar.gz.sha512
sha512sum -c apache-tomcat-${VER}.tar.gz.sha512
```

**期待する結果**：`apache-tomcat-10.1.xx.tar.gz: OK`

> ❗ `OK` 以外が出たら、そのファイルは使わない

## 4. 展開して配置する

```bash
sudo tar -xzf apache-tomcat-${VER}.tar.gz -C <TOMCAT_HOME> --strip-components=1
sudo chown -R tomcat:tomcat <TOMCAT_HOME>
sudo chmod -R u+x <TOMCAT_HOME>/bin
```

**確認**

```bash
ls -l <TOMCAT_HOME>
```

**期待する結果**：`bin` `conf` `webapps` などのディレクトリがあり、所有者が `tomcat`

## 5. systemdのサービスとして登録する

```bash
sudo vi /etc/systemd/system/tomcat.service
```

```ini
[Unit]
Description=Apache Tomcat
After=network.target

[Service]
Type=forking
User=tomcat
Group=tomcat
Environment="JAVA_HOME=/usr/lib/jvm/jre"
Environment="CATALINA_HOME=<TOMCAT_HOME>"
Environment="CATALINA_BASE=<TOMCAT_HOME>"
Environment="CATALINA_PID=<TOMCAT_HOME>/temp/tomcat.pid"
ExecStart=<TOMCAT_HOME>/bin/startup.sh
ExecStop=<TOMCAT_HOME>/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now tomcat
```

**確認**

```bash
systemctl is-active tomcat
sudo ss -lntp | grep 8080
```

**期待する結果**：`active` と表示され、`8080` 番ポートで待ち受けている

## 6. ファイアウォールで8080番を許可する

Webサーバーからの通信だけを許可します。

```bash
sudo firewall-cmd --permanent --add-rich-rule='rule family="ipv4" source address="10.0.1.0/24" port port="8080" protocol="tcp" accept'
sudo firewall-cmd --reload
```

> 💡 `10.0.1.0/24` はWebサーバーのサブネットです。案件のパラメータシートに合わせて変えてください。

## 7. 動作を確認する

```bash
curl -I http://localhost:8080/
```

**期待する結果**：`HTTP/1.1 200`

---

## 切り戻し

```bash
sudo systemctl disable --now tomcat
sudo rm /etc/systemd/system/tomcat.service
sudo systemctl daemon-reload
sudo userdel -r tomcat
```

## 改版履歴

| 版 | 日付 | 内容 | 作成者 |
|---|---|---|---|
| v1.0 | 2026-12-15 | 新規作成 | （記入） |
