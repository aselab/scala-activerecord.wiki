Code examples throughout this guide will refer to one or more of the following models:

```scala
package models

case class Client(name: String, age: Int) extends ActiveRecord {
  lazy val orders = hasMany[Order]
  lazy val roles = hasAndBelongToMany[Role]
} 

object Client extends ActiveRecordCompanion[Client]

case class Order(price: Int) extends ActiveRecord {
  lazy val client = belongsTo[Client]
}

object Order extends ActiveRecordCompanion[Order]

case class Role(name: String) extends ActiveRecord {
  lazy val clients = hasAndBelongToMany[Role]
}

object Role extends ActiveRecordCompanion[Role]

object Tables extends ActiveRecordTables {
  val clients = table[Client]
  val orders = table[Order]
  val roles = table[Role]
}
```

## Single object finder

### `find`

Using `Model.find(primaryKey)`, you can retrieve the object `Option[Model]` corresponding to the specified primary key that matches any supplied options. For example:

```scala
val client = Client.find(10)
// => Some(Client) or None
```

### `findBy`

> **Note :** This method is not type-safe yet. Use the `Model#where` method instead.

Using `Model.findBy((key, value)*)` finds the first record by multiple fieldnames and values. For example:

```scala
val john = Client.findBy("name", "john") 
// => Some(Client("john")) or None

val john25 = Client.findBy(("name", "john"), ("age", 25))
// => Some(Client("john", 25)) or None
```

### `head`

`Model.head` finds the first record instance.
`Model.head` returns `null` if no matching record is found. For example:

```scala
val client = Client.head
// => First client or null
```

### `headOption`

`Model.headOption` finds the first record instance of an `Option`.
`Model.headOption` returns `None` if no matching record is found. For example:

```scala
val client = Client.headOption
// => First Option[Client] or None
```

### `last`

`Model.last` finds the last record instance.
`Model.last` returns `null` if no matching record is found. For example:

```scala
val client = Client.last
// => Last client or null
```

### Find or build a new object

#### `findByOrCreate`

## Multiple objects finder

### `findAllBy`
### `where`

## Ordering

### `orderBy`

## Selecting specific fields

### `select`

## Limit and Offset

### `limit`
### `page`

## Existence of objects

### `exists`

## Calculations

### `count`

## Group and Having

No implement yet.

## Joining tables

### `joins`

## Eager loading associations

### `includes`

## Cache

### `reload`
