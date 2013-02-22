You can use test helper for [specs2](http://etorreborre.github.com/specs2/).

### add sbt settings

Add the following settings in build.sbt or project/Build.scala.

```scala
libraryDependencies ++= Seq(
  "com.github.aselab" % "scala-activerecord" % "0.2-SNAPSHOT",
  "com.github.aselab" % "scala-activerecord-specs" % "0.2-SNAPSHOT" % "test",
  "org.specs2" %% "specs2" % "1.12.3" % "test"
)

resolvers ++= Seq(
  "Sonatype OSS Snapshots" at "https://oss.sonatype.org/content/repositories/snapshots"
)
```

### application.conf example

`run.mode` is `test` in Test.

```scala
test {
  schema = "models.Tables"
  driver = "org.h2.Driver"
  jdbcurl = "jdbc:h2:mem:test"
}

```

### Test examples

You can use the `com.github.aselab.activerecord.ActiveRecordSpecification` trait.

```scala
import com.github.aselab.activerecord._

object SomeModelSpecs extends ActiveRecordSpecification {
  // You can override database configuration in this specs
  override val config = Map("schema" -> "com.example.models.Tables")

  // You can override beforeAll hook
  override def beforeAll = {
    // initialize schema
    super.beforeAll
    // test data creation
    SomeModel("test1").create
  }

  // afterAll hook
  override def afterAll = {
    super.afterAll // reset database and cleanup sessions
  }

  // You can also override before and after hooks
  // override def before
  // override def after

  "sample" should {
    // Some specifications code
  }
}
```

### Auto rollback for each created examples

With mixin `com.github.aselab.activerecord.AutoRollback` trait, automatically rollback for each created examples:

```scala
import com.github.aselab.activerecord._

object SomeModelSpecs extends ActiveRecordSpecification with AutoRollback {
  // beforeAll does not rollback
  override def beforeAll = {
    super.beforeAll
    SomeModel("prepared1").create
    SomeModel("prepared2").create
    SomeModel("prepared3").create
  }

  "context" should {
    "specification example1" in {
       SomeModel("test1").create
       SomeModel("test2").create
       SomeModel("test3").create
       SomeModel.count mustEqual 6
    }

    "specification example2" in {
       SomeModel.count mustEqual 3
    }
  }
}
```
