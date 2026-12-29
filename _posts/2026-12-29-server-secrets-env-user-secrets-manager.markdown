---
layout: post
title:  "環境変数・専用ユーザー・Secrets Managerで考えるサーバーの秘密情報管理"
date:   2026-12-29
description: パスワードの渡し方、Tomcatを専用ユーザーで動かす理由、Secrets Managerが安全とされる理由を、限界も含めて解説します。
---

サーバー運用では「パスワードは環境変数で」「Tomcatは専用ユーザーで」「秘密情報はSecrets Managerに」とよく言われます。どれも正しい助言ですが、**それだけで安全になるわけではありません**。この記事では、それぞれが何を防ぎ、何を防げないのかを整理します。

![3つの対策の役割](/blog/assets/img/secure-ops-layers.svg)

## 1. 環境変数：漏れる経路を減らす

### コマンド引数が危ない理由

```bash
mycmd --password='S3cret!'
```

この書き方では、値が次の場所に残る可能性があります。

- シェルの履歴
- `ps` や `/proc/<PID>/cmdline`（標準的な設定では他のユーザーも読めます）
- コマンドを記録する監査ログ

一方、`/proc/<PID>/environ` を読めるのは、基本的に同じユーザーとrootです。

### 安全な設定のしかた

`export PGPASSWORD='S3cret!'` と直接打つと、結局は履歴に残ります。対話的に入力しましょう（bash）。

```bash
read -rsp 'DB password: ' PGPASSWORD; echo
export PGPASSWORD
psql -h db.example.internal -U app -d appdb
unset PGPASSWORD
```

`psql` は `PGPASSWORD` を自分で読みます。`mycmd -p"$PASS"` のように書くと、シェルが値を展開して引数にするため、環境変数を使う意味が薄れます。

### MCP設定の場合

MCPクライアントの多くは、サーバーに渡す環境変数を設定ファイルの `env` に書けます。値はサーバープロセスに渡るもので、ツール呼び出しのためにLLMへ送る必要はありません。

ただし、次の点に注意してください。

- 設定ファイルに直接書けば、**平文保存と同じ**です。
- AIエージェントがファイル読み取りやシェル実行をできる場合、値を読める可能性があります。
- MCPサーバーがエラーやツールの結果に値を含めると、会話に入ります。

### 防げないこと

同じユーザーの別プロセスやrootからは読めます。子プロセスにも引き継がれ、デバッグ出力やダンプに混ざることもあります。

## 2. 専用ユーザー：被害の範囲を狭める

Webアプリに脆弱性があると、攻撃者は**Tomcatの実行ユーザーの権限で**操作できます。`root` で動かしていればサーバー全体が危険にさらされます。`tomcat` ユーザーなら、基本的にそのユーザーに許可した範囲に限られます。これが最小権限の原則です。

### ファイル権限

プログラム本体はrootが所有し、Tomcatには読み取りだけを許可します。書き込めるのは必要な場所だけにします。

```bash
sudo useradd --system --home-dir /opt/tomcat --shell /usr/sbin/nologin tomcat
sudo chown -R root:tomcat /opt/tomcat
sudo chmod -R u=rwX,g=rX,o= /opt/tomcat
sudo mkdir -p /opt/tomcat/conf/Catalina/localhost
sudo chown -R tomcat:tomcat /opt/tomcat/{logs,temp,work}
```

WARを自動展開する場合は、`webapps` への書き込み権限も必要です。

### systemdでさらに制限する

`/etc/systemd/system/tomcat.service` の例です。パスは環境に合わせてください。

```ini
[Unit]
Description=Apache Tomcat
After=network.target

[Service]
User=tomcat
Group=tomcat
Environment=CATALINA_HOME=/opt/tomcat
ExecStart=/opt/tomcat/bin/catalina.sh run
SuccessExitStatus=143
UMask=0027
NoNewPrivileges=true
PrivateTmp=true
ProtectHome=true
ProtectSystem=strict
ReadWritePaths=/opt/tomcat/logs /opt/tomcat/temp /opt/tomcat/work

[Install]
WantedBy=multi-user.target
```

80番や443番で直接待ち受ける必要がある場合は、rootで起動せず、リバースプロキシを前段に置くか、`AmbientCapabilities=CAP_NET_BIND_SERVICE` を使います。

### あわせて行いたい堅牢化

- 使わない `manager`、`host-manager`、`examples` を削除する
- 使わないAJPコネクタは無効にする（Ghostcat、CVE-2020-1938の対象）

## 3. Secrets Manager：置かない、管理する

![Secrets Managerから取得する流れ](/blog/assets/img/secrets-manager-flow.svg)

### 安全性が高まる理由

| 仕組み | 効果 |
|---|---|
| KMSによる暗号化とTLS通信 | 保存中と通信中の値を保護する |
| IAMによるアクセス制御 | 許可した主体だけが取得できる |
| CloudTrail | いつ、誰がAPIを呼んだか追跡できる |
| 自動ローテーション（要設定） | 漏れた値が使える期間を短くする |
| 実行時の取得 | コードや設定ファイルに平文を置かない |

EC2やECSではIAMロールを使うと、自動更新される一時的な認証情報で取得できます。「秘密を取り出すためのアクセスキー」をサーバーに置く必要がありません。

### 権限は1つのシークレットに絞る

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": "secretsmanager:GetSecretValue",
      "Resource": "arn:aws:secretsmanager:ap-northeast-1:123456789012:secret:prod/app/db-??????"
    }
  ]
}
```

カスタマー管理のKMSキーで暗号化する場合は、そのキーへの `kms:Decrypt` も必要です。

### Tomcatから使う例

AWSが提供する `aws-secretsmanager-jdbc` を使うと、`context.xml` にパスワードを書かずに接続できます。ライブラリと依存JAR、PostgreSQLのJDBCドライバーを配置してください。

```xml
<Resource name="jdbc/appdb"
          auth="Container"
          type="javax.sql.DataSource"
          driverClassName="com.amazonaws.secretsmanager.sql.AWSSecretsManagerPostgreSQLDriver"
          url="jdbc-secretsmanager:postgresql://db.example.internal:5432/appdb"
          username="prod/app/db" />
```

`username` に指定するのはシークレット名です。シークレットには `username` と `password` を含むJSONを保存します。

### 防げないこと

- サーバーを乗っ取られると、攻撃者も同じIAMロールで取得できる可能性があります。
- 取得した値はアプリのメモリ上では平文です。ログに出せば漏れます。
- EC2ではIMDSv2を必須にすると、SSRFなどで認証情報を盗まれるリスクを下げられます。

OCIでは、OCI Vault、IAMポリシー、Instance Principalの組み合わせで同じ考え方を実現できます。

## まとめ

| 対策 | 主に防ぐこと | 防げないこと |
|---|---|---|
| 環境変数 | 履歴や引数からの漏えい | 同じユーザーやrootによる読み取り |
| 専用ユーザー | 侵害後の被害拡大 | 侵害そのもの、そのユーザーが読める情報の漏えい |
| Secrets Manager | 平文の配置、管理されないアクセス | 正規の権限を奪った取得 |

どれか1つに頼らず、組み合わせることが大切です。
