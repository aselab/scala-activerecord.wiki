## スキーマ定義方法

スキーマ定義は `com.github.aselab.aselab.ActiveRecordTables` を継承したオブジェクト内で定義します.

> **Note :** 上記のオブジェクトは `activerecord.conf` の `schema` 設定に記述する必要があります. ([[Database Settings]])

### スキーマ内のテーブル定義を追加する

`com.github.aselab.activerecord.ActiveRecord` を継承したモデルクラス型をパラメータに取る `org.squeryl.Table[T]` 型の定数を,  
上記のスキーマオブジェクト内で「先頭を小文字にしたモデルクラス名に `Table` を付加した名前」で定義します.

例えば, `User` モデルと `Role` モデルを定義していた場合, 以下のような定義を行います.

```scala
package models

import com.github.aselab.activerecord._
import com.github.aselab.activerecord.dsl._

/**
 * Table definition.
 */
object Tables extends ActiveRecordTables {
  // convention: table name must be classNameTable
  val userTable = table[User]
  val roleTable = table[Role]
}
```

## Columns Attributes (Squeryl)

pending

## Defining Relations (Squeryl)

pending