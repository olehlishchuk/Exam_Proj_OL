### libs.ConfigData

- **Package**: `libs`
- **Class**: `ConfigData`

#### Description
Static utilities to fetch values from configuration and UI mapping `.properties` files.

#### Public API
- `static String getUiMappingValue(String key)`
- `static String getCfgValue(String key)`

#### Notes
- Values are returned as `String`. Convert to appropriate type in consumers.
- Reads files:
  - `src/main/java/libs/ConfigProperties.properties`
  - `src/main/java/UIMapping.properties` (if present)

#### Usage
```java
String baseUrl = ConfigData.getCfgValue("base_url");
```