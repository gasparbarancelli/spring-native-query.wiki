Create a DTO

```
public class UserTO {

  private Number id;
  private String name;

  public Number getId() {
    return id;
  }

  public void setId(Number id) {
    this.id = id;
  }

  public String getName() {
    return name;
  }

  public void setName(String name) {
    this.name = name;
  }
  
}
```

Create an interface that extends NativeQuery and a method called findOptionalUserById that takes the user ID by parameter and returns an optional UserTO. In this example we would like to change the parameter name from ID to COD in our SQL.

```
import io.github.gasparbarancelli.NativeQuery;
import io.github.gasparbarancelli.NativeQueryParam;
import java.util.Optional;


public interface UserNativeQuery extends NativeQuery {

    Optional<UserTO> findOptionalUserById(@NativeQueryParam(value = "cod") Number id);

}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called findOptionalUserById.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id", full_name as "name" FROM USER WHERE cod = :cod
```

Below is an example of a rest controller receiving the user id by parameter and returning the Optional of UserTO.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.Optional;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @GetMapping("{id}/optional")
  public Optional<UserTO> findOptionalUser(@PathVariable("id") Number id) {
    return userNativeQuery.findOptionalUserById(id);
  }

}
```