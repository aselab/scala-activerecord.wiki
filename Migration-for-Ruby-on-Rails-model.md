### Sample1

####Ruby ActiveRecord

```ruby
class User < ActiveRecord::Base
  has_many :comments, :foreign_key => "author_id"
end

class Comment < ActiveRecord::Base
  belongs_to :author, :class_name => "User"
end

# ---
# schema.rb
#
create_table "users", :force => true do |t|
  t.string "name"
  t.integer "age"
end

create_table "comments", :force => true do |t|
  t.text "body"
  t.integer "author_id"
end
```

#### Scala ActiveRecord

```scala
case class User(name: String, age: Int) extends ActiveRecord {
  lazy val comments = hasMany[Comment](foreignKey = "authorId")
}

object User extends ActiveRecordConpanion[User]

case class Comment(body: String) extends ActiveRecord {
  val authorId: Long = 0
  lazy val author = belongsTo[User](foreignKey = "authorId")
}

object Comment extends ActiveRecordConpanion[Comment]

object Tables extends ActiveRecordTables {
  val users = table[User]
  val comments = table[Comment]
}
```