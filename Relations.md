# Relations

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
