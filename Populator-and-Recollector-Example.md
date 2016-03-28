In this example we'll Login a User to an application that will show his data and will permit to edit it and uploaded to the server. Let's declare the User Model.

When the user is logged in the application, the data of the user will be downloaded from the server and stored in the Local Data Base, when this data is modified in the application it will be uploaded to the server and also stored in the Database. If an error while authenticating, it will be shown in a Toast.

```java
@LocalDBModel
@ServerModel(
    baseUrl="http://example.com",
    post={"/user/auth", "/user/update/{query}"}
)
@UseModel 
@EBean
public class User extends Model {
    int remote_id;

    @Column String name;
    @Column String image;

    @Column String email;
    String password;

    boolean successful;
    String message;

    static void getResponse(Response response) {
        successful = response.isSuccessful();
        message = response.message();
    }
}
```

```java
public class LoginActivity extends Activity {
    @Model 
    @UseModel
    @Recollector
    User_ user;

    @Action({
        "user",
        "!user.isSuccessful()?? -> {user.getMessage()}",
        "finish();"
    })
    S3<PutModel, Toast, MainActivity> btnLogin;
}
```

```java
public class MainActivity extends Activity {
    @Model
    @Populator
    @Recollector
    User user;

    @Action({
        "query={user.getRemoteId()} $orderBy=2 -> user"
        "user.isSuccessful()?? -> ui: User Data has been saved",
        "ui: {user.getMessage()}"
    })
    S3<PutModel, Toast, Toast> btnSave;
}
```