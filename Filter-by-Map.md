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

In this intercace we just pass our Map as a parameter.

```
import io.github.gasparbarancelli.NativeQuery;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface UserNativeQuery extends NativeQuery {

  List<UserTO> findWithMap(Map<String, Object> params);
  
}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called findWithMap.sql, this file must have the same name as the method created in the interface above. When going through the map we are using your key as the name of the column to be filtered and also adding the name of the parameter where the value will be injected.

```
SELECT cod as "id", full_name as "name" FROM USER
WHERE 1=1
-- <#list params?keys as key>
AND  ${key}= :${key}
-- </#list>
```

Observe an implementation of the `findWithMap` method, where we add the name of the column we want to filter which is its value.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.*;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;
  
  @GetMapping("map")
  public List<UserTO> findWithMap() {
    Map<String, Object> map = new HashMap<>();
    map.put("cod", 1);
    map.put("full_name", "Gaspar");
    return userNativeQuery.findWithMap(map);
  }


}
```