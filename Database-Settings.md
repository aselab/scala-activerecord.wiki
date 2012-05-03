[BoneCP]: http://jolbox.com/
[HOCON]: https://github.com/typesafehub/config

# Database Settings

## Running modes

A running mode is defined by setting system property `run.mode`, and you can separate database configuration.
> **Note :** default value is `dev`.

## Configuration file

Configuration file named `application.conf`, located on classpath (e.g. `src/main/resources/application.conf`),
and written in [HOCON] format.

### activerecord.conf example

The format is `[running mode].[setting key] = [setting value]`.

```scala
dev {
  schema = "models.Tables"
  driver = "org.postgresql.Driver"
  jdbcurl = "jdbc:postgresql://hostname:5432/dbname"
  username = "user"
  password = "xxxxxxxx"
  partitionCount = 5
  maxConnectionsPerPartition = 1
  minConnectionsPerPartition = 5
}

test {
  schema = "models.Tables"
  driver = "org.h2.Driver"
  jdbcurl = "jdbc:h2:mem:test"
}
```

If you set system property "run.mode" test, H2 JDBC driver is used.

### 設定可能項目

設定可能項目は以下の通りです.

設定名   |   型  | 説明                 | デフォルト値
--------|-------|---------------------|------------
schema  | 文字列 | スキーマ定義クラス名   | "models.Tables"
driver  | 文字列 | DB接続ドライバクラス名 | "org.h2.Driver"
jdbcurl | 文字列 | JDBC接続文字列       | "jdbc:h2:mem:activerecord"
username | 文字列 | DB接続ユーザ名       | (なし)
password | 文字列 | DB接続パスワード     | (なし)
partitionCount | 整数値 | BoneCP partitionCount | (なし)
maxConnectionsPerPartition | 整数値 | BoneCP maxConnectionsPerPartition | (なし) 
minConnectionsPerPartition | 整数値 | BoneCP minConnectionsPerPartition| (なし)

> **Note :** JDBC datasource is managed by [BoneCP].