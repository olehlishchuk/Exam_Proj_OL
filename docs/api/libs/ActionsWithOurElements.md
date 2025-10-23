### libs.ActionsWithOurElements

- **Package**: `libs`
- **Class**: `ActionsWithOurElements`

#### Description
Helper around Selenium `WebDriver` to safely interact with elements.

#### Public API
- `ActionsWithOurElements(WebDriver webDriver)`
- `void enterTextInToElement(WebElement element, String text)`
- `void clickOnElement(WebElement element)`
- `boolean isElementDisplayed(WebElement element)`
- `void selectTextInDD(WebElement element, String text)`

#### Usage
```java
WebDriver driver = ...;
ActionsWithOurElements actions = new ActionsWithOurElements(driver);
WebElement input = driver.findElement(By.cssSelector("input[name=q]"));
actions.enterTextInToElement(input, "apples");
```