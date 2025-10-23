### pages.ParentPage

- **Package**: `pages`
- **Class**: `ParentPage`

#### Description
Abstract base class for all Page Objects. Initializes WebElements via `PageFactory`, sets up logging, and composes `ActionsWithOurElements`. Builds `expectedUrl` from `base_url` + relative path.

#### Public API
- `ParentPage(WebDriver webDriver, String relativeUrl)`
- `String getCurrentUrl()`
- `void checkUrl()`

#### Usage
```java
public class SomePage extends ParentPage {
  public SomePage(WebDriver driver) { super(driver, "/relative"); }
}
```