### pages.EditHomePage

- **Package**: `pages`
- **Class**: `EditHomePage` extends `ParentPage`

#### Description
Edit profile page under `/account/edit`.

#### Public API
- `EditHomePage(WebDriver webDriver)`
- `void clickEditHomePage()`
- `void enterFullNameInToInput(String fullName)`
- `void selectLanguageNameInDD(String languageName)`
- `void clickButtonSave()`

#### Usage
```java
EditHomePage edit = new EditHomePage(driver);
edit.clickEditHomePage();
edit.enterFullNameInToInput("John Smith");
edit.selectLanguageNameInDD("Deutsch");
edit.clickButtonSave();
```