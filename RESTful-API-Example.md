```java
@UseModel
@LocalDBModel( defaultQuery = "current=1")

@ServerModel(
        baseUrl= Config.SERVER,
        getHeaders = "Authorization=Bearer {token.getAccessToken()}"

        load = {
                @ServerRequest(
                        name = "list",
                        action = "user"
                ),
                @ServerRequest(
                        name = "read",
                        action = "user/{remote_id}"
                )
        },

        put = {
                @ServerRequest(
                        name = "create",
                        method = ServerRequest.RequestMethod.Post,
                        action = "user",
                        model = "this"
                ),
                @ServerRequest(
                        name = "update",
                        method = ServerRequest.RequestMethod.Put,
                        action = "user/{remote_id}",
                        model = "this"
                ),
                @ServerRequest(
                        name = "delete",
                        method = ServerRequest.RequestMethod.Delete,
                        action = "user/{remote_id}"
                )
        }
)

@EBean
public class User extends BaseModel {
    @Model
    static Token_ token;

    String name;
    String email;
    String image;
    String password;
}
```