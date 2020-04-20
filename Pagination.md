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

Simply by adding the `Pageable` parameter to our method, the query is already executed with pagination and sorting.

```
import io.github.gasparbarancelli.NativeQuery;
import org.springframework.data.domain.Pageable;

import java.util.List;


public interface UserNativeQuery extends NativeQuery {

  List<UserTO> findActiveUsers(Pageable pageable);
  
}
```
Create a folder called nativeQuery inside the resource folder and in that folder create a file called findActiveUsers.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id", full_name as "name" FROM USER WHERE ACTIVE = true
```

Example of a controller receiving the `page` and `size` used to page the records by parameter.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;
  
  @GetMapping("active")
  public List<UserTO> findUsers(
          @RequestParam(value = "page", defaultValue = "0", required = false) int page,
          @RequestParam(value = "size", defaultValue = "10", required = false) int size) {
    return userNativeQuery.findActiveUsers(PageRequest.of(page, size));
  }

}
```