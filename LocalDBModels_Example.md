In this Example, let's use @LocalDBModel to create an User Model, store it in SQLite and reloaded.

This is the User Model

```java
@LocalDBModel
@UseModel
@EBean
public class User extends Model {
    @Column String name;
    @Column String email;
    @Column int age;
}

```

Now we can inject this model in any Enhanced View, here is an example in an Enhanced Activity.

```java
@EActivity(R.layout.activity_main)
public class EnhancedActivity extends Activity {
    @Model
    User_ user;

    @AfterInject
    void setUser() {
        if (user.getId() == -1) { //This means the model was not found in the Local DB. Generate it inline
            user.setName("Alice");
            user.setEmail("alice@example.com");
            user.setAge(22);
            user.save();
        } else {
           //The model already exists in the Local DB, do something with it.
        }
    } 
}
```

### Let's query ###

By default, when a User is injected from the Local DB, the first founded field is used. This is very useful if you want to store only an instance of the current user using the application... But let's say that you have in your DB a list of Users and you want to query only one of them satisfying a specific condition, let's do it like

```java
@EActivity(R.layout.activity_main)
public class ImageActivity extends Activity {
    @Model(query="age > 24");
    User_ user;
}
```

If you want to get a set of users, not only one, you can do it simply using a List:

```java
@EActivity(R.layout.activity_main)
public class ImageActivity extends Activity {
    @Model(query="age > 24");
    List<User_> users;
}
```

you can order also your elements:

```java
@EActivity(R.layout.activity_main)
public class ImageActivity extends Activity {
    @Model(query="age > 24", orderBy="name DESC");
    List<User_> users;
}
```

if you want to create a more complex query, you can make a direct select over the table:

```java
@EActivity(R.layout.activity_main)
public class ImageActivity extends Activity {
    @Model(query="SELECT * FROM users WHERE age BETWEEN 24 AND 29 ORDER BY age");
    List<User_> users;
}
```

And of course, you can use the formatted sintax for the query to access any other function or field.

```java
@EActivity(R.layout.activity_main)
public class ImageActivity extends Activity {
    @Model(query="SELECT * FROM users WHERE age BETWEEN %s AND %s ORDER BY age; getMinAge(); getMaxAge()");
    List<User_> users;

    public int getMinAge() {
        //Return the minimum age
    }


    public int getMaxAge() {
        //Return the maximum age
    }
}
```

