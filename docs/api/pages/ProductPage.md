### pages.ProductPage

- **Package**: `pages`
- **Class**: `ProductPage` extends `ParentPage`

#### Description
Product results page for apples.

#### Public API
- `ProductPage(WebDriver webDriver)`
- `boolean isProductDisplayed()`

#### Usage
```java
ProductPage productPage = new ProductPage(driver);
boolean visible = productPage.isProductDisplayed();
```