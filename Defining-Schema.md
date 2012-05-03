# Defining Schema

## スキーマ定義方法

スキーマ定義は `com.github.aselab.aselab.ActiveRecordTables` を継承したオブジェクト内で定義します.

> **Note :** 上記のオブジェクトは `activerecord.conf` の `schema` 設定に記述する必要があります. ([[Database Settings]])

### スキーマ内のテーブル定義を追加する

`com.github.aselab.activerecord.ActiveRecord` を継承したモデルクラス型をパラメータに取る `org.squeryl.Table[T]` 型の定数を,  
上記のスキーマオブジェクトで定義します.

例えば, `User` モデルと `Role` モデルを定義していた場合, 以下のような定義を行います.

```scala
package models

import com.github.aselab.activerecord._
import com.github.aselab.activerecord.dsl._

/**
 * Table definition.
 */
object Tables extends ActiveRecordTables {
  val users = table[User]
  val roles = table[Role]
}
```

### テーブルの初期化と終了処理

作成したモデルを使用してDB操作を行うためには, 初期化を行う必要があります.

アプリケーション起動時に作成したスキーマオブジェクトの `initialize` メソッドを実行して下さい.

```scala
Tables.initialze
```

また, アプリケーション終了時にはコネクションプール切断などの処理を行うため,

作成したスキーマオブジェクトの `cleanup` メソッドを実行して下さい.

```scala
Tables.cleanup
```

## Columns Attributes (Squeryl)

pending

## Defining Relations

### One-to-One

It is not supported yet.

### One-to-Many

```scala
object Tables extends ActiveRecordTables {
  val users = table[User]
  val groups = table[Group]

  // Declare oneToMany relation between tables.
  // Make sure the first argument is "one" side, the second is "many" side.
  val groupToUsers = oneToMany(groups, users)
}

case class User(name: String) extends ActiveRecord {
  // ManyToOne relation 
  lazy val group = belongsTo[Group]

  // Many side model must declare foreign key field.
  // Naming convension is className(camel case) + "Id"
  val groupId: Long = 0
}

case class Group(name: String) extends ActiveRecord {
  // OneToMany relation
  lazy val users = hasMany[User]
}

object User extends ActiveRecordCompanion[User]
object Group extends ActiveRecordCompanion[Group]
```

### Many-to-Many

#### HABTM relationship

```scala
object Tables extends ActiveRecordTables {
  val users = table[User]
  val groups = table[Group]

  // Declare manyToMany relation between tables.
  // Intermediate table is created automatically.
  val usersToGroups = manyToMany(users, groups)
}

case class User(name: String) extends ActiveRecord {
  // ManyToMany(HABTM) relation 
  lazy val groups = hasAndBelongsToMany[Group]
}

case class Group(name: String) extends ActiveRecord {
  // ManyToMany(HABTM) relation
  lazy val users = hasAndBelongsToMany[User]
}

object User extends ActiveRecordCompanion[User]
object Group extends ActiveRecordCompanion[Group]
```

#### hasManyThrough relationship

```scala
object Tables extends ActiveRecordTables {
  val users = table[User]
  val projects = table[Project]
  val roles = table[Role]
  val memberships = table[Membership]

  // Declare manyToMany relation between tables.
  // The middle argument is intermediate table.
  val projectsToUsers = manyToMany(projects, memberships, users)

  // Other relations
  val projectToMemberships = oneToMany(projects, memberships)
  val userToMemberships = oneToMany(users, memberships)
  val roleToMemberships = oneToMany(roles, memberships)
}

case class User(name: String) extends ActiveRecord {
  // ManyToMany(hasManyThrough) relation 
  lazy val projects = hasManyThrough[Project, Membership]

  lazy val memberships = hasMany[Membership]
}

case class Project(name: String) extends ActiveRecord {
  // ManyToMany(hasManyThrough) relation
  lazy val users = hasManyThrough[User, Membership]

  lazy val memberships = hasMany[Membership]
}

case class Role(name: String) extends ActiveRecord {
  lazy val memberships = hasMany[Membership]
}

// Intermediate table's model must extend IntermediateRecord instead of ActiveRecord.
case class Membership() extends IntermediateRecord {
  // IntermediateRecord must define id with composite keys.
  def id = compositeKey(projectId, userId)

  // Declare foreign keys
  val userId: Long = 0
  val projectId: Long = 0
  val roleId: Long = 0

  // relations
  lazy val user = belongsTo[User]
  lazy val project = belongsTo[Project]
  lazy val role = belongsTo[Role]
}

object User extends ActiveRecordCompanion[User]
object Project extends ActiveRecordCompanion[Project]
object Role extends ActiveRecordCompanion[Role]

// IntermediateRecord's companion object must extend IntermediateRecordCompanion
object Membership extends IntermediateRecordCompanion[Membership]
```