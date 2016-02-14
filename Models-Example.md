In this Example, let's create an User Model, injected in an activity and use the generated getter and setters.

This is out Model

```java
@UseModel
@EBean
public class User extends Model {
    String name;
    String email;
    int age;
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
        user.setName("Alice");
        user.setEmail("alice@example.com");
        user.setAge(22);
    } 
}
```

or we can inject a List of these models, and instantiate a specific amount of them:


```java
@EActivity(R.layout.activity_main)
public class EnhancedActivity extends Activity {
    @Model(query="count=10")
    List<User_> users;

    @AfterInject
    void setUsers() {
        for (int i=0; i < users.size(); i++) {
            User_ user = users.get(i);

            user.setName("User " + i);
            user.setEmail("user" + i + "@example.com");
            user.setAge(20+i);
        }
    } 
}
```