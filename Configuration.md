In your project add the dependency of the library, let's take an example using maven.

```
<dependency>
    <groupId>io.github.gasparbarancelli</groupId>
    <artifactId>spring-native-query</artifactId>
    <version>1.0.23</version>
</dependency>
```    

First define in your configuration file the package scan of your project, The files application.properties, bootstrap.properties, application.yaml, application.yml, bootstrap.yml and bootstrap.yaml are supported, the property.

If you use properties file

``` properties
native-query.package-scan=io.github.gasparbarancelli.demospringnativequery
native-query.file.sufix=sql
```
If you use yml file

``` yml
native-query:
  package-scan: io.github.gasparbarancelli.demospringnativequery
  file:
    sufix: sql
```

We can also define programatically implementing the interface NativeQueryConfig.

``` java
import io.github.gasparbarancelli.NativeQueryConfig;

public class NativeQueryDefaultConfig implements NativeQueryConfig {

    @Override
    public String getPackageScan() {
        return "io.github.gasparbarancelli.demospringnativequery";
    }

    @Override
    public String getFileSufix() {
        return "sql";
    }

}
```