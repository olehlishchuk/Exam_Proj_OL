### pages.MainPage

- **Package**: `pages`
- **Class**: `MainPage` extends `ParentPage`

#### Description
Main marketplace page under `https://all.biz`.

#### Public API
- `MainPage(WebDriver webDriver)`
- `void openMainPage()`
- `void inputInSearch(String search)`
- `void clickButtonSearch()`
- `boolean isbuttonSearchDisplayed()`
- `void enterTextInToSearch(String search)`
- `void InputProductInToSearch()`

#### Usage
```java
mainPage.openMainPage();
mainPage.inputInSearch("apples");
mainPage.clickButtonSearch();
```