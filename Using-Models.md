# Using Models

## Defining models

A pair of a case class and its companion object is mapped to a database table.

The case class, extends `com.github.aselab.activerecord.ActiveRecord`, corresponds to records in the table and provides CRUD logic, etc.

The companion object, extends `com.github.aselab.activerecord.ActiveRecordCompanion[T]`, corresponds to the table and provides query logic, etc.
> **Note :** `T` is a type of corresponding ActiveRecord class

```scala
package models

import com.github.aselab.activerecord._

case class Person(var name: String, var age: Int) extends ActiveRecord

object Person extends ActiveRecordCompanion[Person]
```

## Basic operations

### Create

```scala
Person("person1", 15).save
```

### Find

```scala
Person.findBy("name", "person1")                      // => Some(Person("person1", 15))
Person.findBy("name", "not exists").                  // => None
Person.findBy("name" -> "person1", "age" -> 15)       // => Some(Person("person1", 15))
Person.where(_.age gte 10).toList                     // => List(Person("person1", 15))
Person.all.toList                                     // => List(Person("person1", 15))
```

### Update

The fields should be declared as var.

```scala
val person = Person.findBy("name", "person1").get
person.name = "new name"
person.age = 21
person.save
```

If you want to make it immutable, you should declare all fields as constructor arguments and use auto generated copy method of the case class.
> **Note :** You must also declare `override val id` because `id` field is declared in base class.

```scala
case class Person(name: String, age: Int, override val id: Long = 0) extends ActiveRecord

val person = Person.findBy("name", "person1").get
person.copy(name = "new name", age = 21).save
```

### Delete

```scala
// Delete single record
val person = Person.findBy("name", "person1").get
person.delete

// Delete all records
Person.deleteAll
```

## Transaction (Squeryl)

ToDo
