## Validation overview

TODO

## Built-in validations

Annotation | Options |  Validation
---------|--------|--------
@Required | |Check for null or empty or white space only string.
@Length | min = 0, max = Integer.MAX_NUM|Check for string length between `min` to `max`.
@Range | min = Double.NEGATIVE_INFINITY, max = Double.POSITIVE_INFINITY|Check for numeric value between `min` to `max`.
@Accepted | |Check for value is `true`.
@Email | |Check for string is e-mail formatted.
@Unique | |Check for the unique field value in DB.
@NumberEnum | value |Check if a numeric array `value` contains field value.
@StringEnum | value |Check if a string array `value` contains field value.
@Format| value |Check if a regular expression `value` matches field value.
@Confirmation| value = "" |Check if the same value is set in the field name of `value`, and with a `_confirmation` suffix field.

### Default error messages

The default error messages are defined by [activerecord.properties](https://github.com/aselab/scala-activerecord/blob/master/src/main/resources/activerecord.properties)

### Annotation common options

- `message`
- `on`

#### `message`

The `message` option is a string type. This option lets you specify the message that will be added to the `com.github.aselab.activerecord.Errors` collection when validation fails.
> **Note :** Can also be set the resource file. (e.g.: `src/main/resources/activerecord_en.properties`)

```scala
case class User(@Required(message="custom message") name: String) extends ActiveRecord
object User extends ActiveRecordCompanion[User]

val user = User("").create
println(user.errors.messges) // => Seq("custom message")
```

#### `on`

The `on` option is a string type.  This option lets you specify when the validation should happen.

- `save` : The model validation on save. (on both create and update. it's default value)
- `create` : The model validation only when a record is created.
- `update` : The model validation only when a record is updated.

```scala
// it will be possible to update name with a empty value.
case class User(@Required(on="create") name: String) extends ActiveRecord

// it will be possible to create name with a empty value.
case class Person(@Required(on="update") name: String) extends ActiveRecord

// the default (validates on both create and update)
case class Group(@Required(on="save") name: String) extends ActiveRecord
```

## How to create the custom validation

TODO
