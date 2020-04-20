Create an interface that extends NativeQuery and a method called getUserName that takes a user's id by parameter and returns a string containing the user's name.

```
import io.github.gasparbarancelli.NativeQuery;


public interface UserNativeQuery extends NativeQuery {

    String getUserName(Number id);

}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called getUserName.sql, this file must have the same name as the method created in the interface above.

```
SELECT full_name as "name" FROM USER WHERE cod = :id
```


Below is an example of a rest controller receiving the user id by parameter and returning the user name.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @GetMapping("{id}/name")
  public String getUserName(@PathVariable("id") Number id) {
    return userNativeQuery.getUserName(id);
  }

}
```