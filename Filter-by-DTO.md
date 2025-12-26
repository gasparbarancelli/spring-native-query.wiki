Create these two DTO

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

```
import io.github.gasparbarancelli.NativeQueryOperator;
import io.github.gasparbarancelli.NativeQueryParam;
import lombok.*;

@Data
public class UserFilter {
  private Number id;
  
  // Custom operator, when add parameter value in query and jwitg, the paramter is transformed
  @NativeQueryParam(value = "name", operator = NativeQueryOperator.CONTAINING)
  private String name;

}
```

We added our DTO as a method parameter and through the annotation `NativeQueryParam` we chose to add all fields of the class to our template.

```
import io.github.gasparbarancelli.NativeQuery;
import io.github.gasparbarancelli.NativeQueryParam;
import org.springframework.stereotype.Repository;

import java.util.List;

@Repository
public interface UserNativeQuery extends NativeQuery {
  
  // Add fields children of parameter
  List<UserTO> findUsersByFilter(@NativeQueryParam(value = "filter", addChildren = true) UserFilter filter);
  
}
```

Create a folder called nativeQuery inside the resource folder and in that folder create a file called findUsersByFilter.sql, this file must have the same name as the method created in the interface above. 
Note that we are validating the parameters informed and adding in our queries only those that were different from null. By convention we add a prefix with the value assigned in the annotation `NativeQueryParam` followed by the name of the class property.

```
SELECT cod as "id", full_name as "name" FROM USER
WHERE 1=1
-- <#if filterId??>
AND cod = :filterId
-- </#if>
-- <#if filterName??>
AND full_name like :filterName
-- </#if>
```

The controller receives as a parameter a DTO that will be used in our filters.

```
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.web.bind.annotation.*;

import java.util.List;

@RestController
@RequestMapping("user")
public class UserController {

  @Autowired private UserNativeQuery userNativeQuery;

  @PostMapping("filter")
  public List<UserTO> findUsers(@RequestBody UserFilter filter) {
    return userNativeQuery.findUsersByFilter(filter);
  }

}
```