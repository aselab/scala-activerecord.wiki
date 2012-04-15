[BoneCP]: http://jolbox.com/
[HOCON]: https://github.com/typesafehub/config

# Database Settings

## 実行モードの指定方法

システムプロパティの`run.mode`によって実行モードを指定します.
> **Note :** デフォルトでは`dev`が設定されています.

## 設定の定義方法

scala-activverecord は [BoneCP] でDB管理を行なっています.

設定を定義する場合, クラスパス上の `activerecord.conf` に記述します. (例: `src/main/resources/activerecord.conf`)

`[実行モード].[設定名] = [設定値]` の形式で記述します.

> **Note :** 設定形式は [HOCON] 形式です.

### activerecord.conf 設定例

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
