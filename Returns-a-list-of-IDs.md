Create an interface that extends NativeQuery and a method called getUsersId and returns a List of Number.

```
import io.github.gasparbarancelli.NativeQuery;
import java.util.List;


public interface UserNativeQuery extends NativeQuery {

    List<Number> getUsersId();

}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called getUsersId.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id" FROM USER
```


Below is an example of a rest controller.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @GetMapping("ids")
  public List<Number> getIds() {
    return userNativeQuery.getUsersId();
  }

}
```