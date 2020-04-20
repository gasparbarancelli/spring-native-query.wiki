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

Create an interface that extends NativeQuery and a method called findUsers that makes a List of the DTO created above.

```
import io.github.gasparbarancelli.NativeQuery;
import java.util.List;


public interface UserNativeQuery extends NativeQuery {

    List<UserTO> findUsers();

}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called findUsers.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id", full_name as "name" FROM USER
```


Below is an example of a controller returning a DOT List.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @GetMapping()
  public List<UserTO> findUsers() {
    return userNativeQuery.findUsers();
  }

}
```