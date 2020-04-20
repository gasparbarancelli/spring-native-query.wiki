Create an interface that extends NativeQuery and a method called getOptionalUserNamethat takes a user's id by parameter and returns an optional of string containing the user's name.

```
import io.github.gasparbarancelli.NativeQuery;
import java.util.Optional;


public interface UserNativeQuery extends NativeQuery {

    Optional<String> getOptionalUserName(Number id);

}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called getOptionalUserName.sql, this file must have the same name as the method created in the interface above.

```
SELECT full_name as "name" FROM USER WHERE cod = :id
```


Below is an example of a rest controller receiving the user id by parameter and returning the user name.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.Optional;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @GetMapping("{id}/optional/name")
  public Optional<String> getOptionalUserName(@PathVariable("id") Number id) {
    return userNativeQuery.getOptionalUserName(id);
  }

}
```