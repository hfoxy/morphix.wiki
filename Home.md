# Morphix
Morphix is a lightweight library for mapping Java objects to/from [MongoDB](http://www.mongodb.org/).
Morphix provides an easy to use Query API for retrieving objects from your database.
Morphix uses annotations to describe classes, meaning no additional files or setup has to be done to get it working.

## Features
* Support for lifecycle methods and listeners
* Supports mapping of multidimensional objects, such as `List<List<String>>` and `String[][]`
* Ignores null or empty fields by default (can be changed in the `@Entity` annotation
* Support for polymorphic types, by storing the class in the object
* Support for field specific lifecycle listeners

## Including Morphix in your project
### Maven

```xml
<repository>
    <id>komp-repo</id>
    <url>http://repo.kompking.info/nexus/content/groups/public</url>
</repository>
```

```xml
<dependency>
    <groupId>me.hfox</groupId>
    <artifactId>morphix</artifactId>
    <version>1.3.6</version>
</dependency>
```

You will also need to add the MongoDB driver as a dependency. Any 2.x version should work.

## Example Entity

```java
@Entity("users")
public class User {

    private String username;
    private String email;
    private String password;

    @CreatedAt
    @Property("created_at")
    private Date createdAt;

    @Transient
    private boolean notStored;

    public User(String username, String email, String password) {
        this.username = username;
        this.email = email;
        this.password = password;
    }

    @PostDelete
    public void postDelete() {
        this.password = null;
    }

}
```
```