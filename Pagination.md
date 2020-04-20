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

The method must return an object of type `Page` and receive as a parameter an object of type `Pageable`.

```
import io.github.gasparbarancelli.NativeQuery;
import org.springframework.data.domain.Pageable;
import org.springframework.data.domain.Page;

import java.util.List;


public interface UserNativeQuery extends NativeQuery {

  Page<UserTO> findActiveUsersWithPage(Pageable pageable);
  
}
```
Create a folder called nativeQuery inside the resource folder and in that folder create a file called findActiveUsersWithPage.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id", full_name as "name" FROM USER WHERE ACTIVE = true
```

Example of a controller receiving the `page` and `size` used to page the records by parameter.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;
import org.springframework.data.domain.Page;

import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;
  
  @GetMapping("activeWithPage")
  public Page<UserTO> findActiveUsersWithPage(
          @RequestParam(value = "page", defaultValue = "0", required = false) int page,
          @RequestParam(value = "size", defaultValue = "5", required = false) int size) {
    return userNativeQuery.findActiveUsersWithPage(PageRequest.of(page, size));
  }

}
```