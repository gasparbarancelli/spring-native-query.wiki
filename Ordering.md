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


Adding just one `Sort` object per parameter, the sorting is done, without needing to change the sql query.

```
import io.github.gasparbarancelli.NativeQuery;
import org.springframework.data.domain.Sort;

import java.util.List;


public interface UserNativeQuery extends NativeQuery {

  List<UserTO> findActiveUsersWithSort(Sort sort);
  
}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called findActiveUsersWithSort.sql, this file must have the same name as the method created in the interface above.

```
SELECT cod as "id", full_name as "name" FROM USER WHERE ACTIVE = true
```

Example of a controller receiving the parameter name of the column you want to use for ordering the records.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.data.domain.Sort;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;
  
  @GetMapping("activeWithSort")
  public List<UserTO> findActiveUsersWithSort(
        @RequestParam(value = "columnName") String columnName) {
    return userNativeQuery.findActiveUsersWithSort(Sort.by(columnName));
  }

}
```