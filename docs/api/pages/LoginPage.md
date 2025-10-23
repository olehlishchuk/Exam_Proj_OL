### pages.LoginPage

- **Package**: `pages`
- **Class**: `LoginPage` extends `ParentPage`

#### Description
Login page object for `https://profile.all.biz`.

#### Public API
- `LoginPage(WebDriver webDriver)`
- `void openLoginPage()`
- `void enterEmail(String login)`
- `void enterPassword(String passWord)`
- `void clickButtonLogIn()`
- `boolean isButtonLogInDisplayed()`
- `void loginInToApp(String email, String passWord)`
- `void validLoginInToApp()`

#### Usage
```java
loginPage.openLoginPage();
loginPage.enterEmail("user@example.com");
loginPage.enterPassword("secret");
loginPage.clickButtonLogIn();
```