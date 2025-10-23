### pages.HomePage

- **Package**: `pages`
- **Class**: `HomePage` extends `ParentPage`

#### Description
Account home/profile page at relative URL `/account`.

#### Public API
- `HomePage(WebDriver webDriver)`
- `boolean isMyProfileDisplayed()`
- `void clickOnMenuEdit()`
- `void enterFullName(String fullName)`
- `void clickButtonSave()`
- `boolean isButtonSaveDisplayed()`
- `void enterOldPassword(String passWordOld)`
- `void enterNewPassword(String passWordNew)`
- `void confirmNewPassword(String passWordConfirm)`
- `void resetPassword(String passWordOld, String passWordNew, String passWordConfirm)`
- `void clickOnPasswordReset()`
- `void clickButtonPreview()`
- `boolean isButtonPreviewDisplayed()`
- `void resetCurrentPassword()`
- `void selectLanguageNameInDD(String Deutsch)`
- `boolean isPasswordReseted()`
- `boolean isProductDisplayed()`

#### Usage
```java
loginPage.validLoginInToApp();
homePage.clickOnMenuEdit();
homePage.enterFullName("Jane Doe");
homePage.clickButtonSave();
```