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

Using the annotation `NativeQuerySql` we do not need to create a file containing the SQL query.

```
import io.github.gasparbarancelli.NativeQuery;

import java.util.List;


public interface UserNativeQuery extends NativeQuery {

  @NativeQuerySql("SELECT cod as \"id\", full_name as \"name\" FROM USER")
  List<UserTO> findBySqlInline();
  
}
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
  
  @GetMapping("inline")
  public List<UserTO> findBySqlInline() {
    return userNativeQuery.findBySqlInline();
  }

}
```