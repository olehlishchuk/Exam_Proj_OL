### libs.ConfigProperties

- **Package**: `libs`
- **Interface**: `ConfigProperties` extends `org.aeonbits.owner.Config`

#### Description
Owner configuration interface mapping configuration keys to strongly-typed accessors.

#### Public API (methods)
- `long TIME_FOR_DFFAULT_WAIT()`
- `long TIME_FOR_EXPLICIT_WAIT_LOW()`
- `long TIME_FOR_EXPLICIT_WAIT_HIGHT()`
- `String base_url()`
- `String DATA_FILE()`
- `String DATA_FILE_PATH()`
- `String Oracle()`
- `String MySQL()`
- `String sqlServer()`
- `String MySQL_DB()`
- `String MySQL_DB_USER()`
- `String MySQL_DB_PASSWORD()`

#### Usage
```java
ConfigProperties cfg = ConfigFactory.create(ConfigProperties.class);
String baseUrl = cfg.base_url();
```