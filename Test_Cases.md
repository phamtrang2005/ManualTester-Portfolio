# TEST CASES – E-COMMERCE WEBSITE

**Project:** E-commerce Website – Manual Testing  
**Website:** https://www.saucedemo.com/  
**Testing Type:** Manual Functional Testing  
**Test Environment:** Windows 10/11 – Google Chrome

## 1. Test Data

| Data | Value |
|---|---|
| Valid Username | standard_user |
| Valid Password | secret_sauce |
| Invalid Username | invalid_user |
| Invalid Password | wrong_password |
| First Name | Trang |
| Last Name | Pham |
| Postal Code | 100000 |

**Note:** Use the standard_user account for normal functional testing. Invalid credentials are used for negative testing.

## 2. Login Module

### TC_LOGIN_001 – Login with valid credentials

- **Preconditions:** User is on the Login page.
- **Test Data:** standard_user / secret_sauce
- **Steps:**
  1. Enter valid username.
  2. Enter valid password.
  3. Click Login.
- **Expected Result:** User successfully logs in and is redirected to the Products page.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGIN_002 – Login with invalid username

- **Preconditions:** User is on the Login page.
- **Test Data:** invalid_user / secret_sauce
- **Steps:**
  1. Enter invalid username.
  2. Enter valid password.
  3. Click Login.
- **Expected Result:** Login is rejected and an appropriate error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGIN_003 – Login with invalid password

- **Preconditions:** User is on the Login page.
- **Test Data:** standard_user / wrong_password
- **Steps:**
  1. Enter valid username.
  2. Enter invalid password.
  3. Click Login.
- **Expected Result:** Login is rejected and an appropriate error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGIN_004 – Login with empty username

- **Preconditions:** User is on the Login page.
- **Test Data:** Empty username / secret_sauce
- **Steps:**
  1. Leave username empty.
  2. Enter valid password.
  3. Click Login.
- **Expected Result:** Login is rejected and a required username error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGIN_005 – Login with empty password

- **Preconditions:** User is on the Login page.
- **Test Data:** standard_user / Empty password
- **Steps:**
  1. Enter valid username.
  2. Leave password empty.
  3. Click Login.
- **Expected Result:** Login is rejected and a required password error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGIN_006 – Login with both fields empty

- **Preconditions:** User is on the Login page.
- **Test Data:** Empty username / Empty password
- **Steps:**
  1. Leave username and password empty.
  2. Click Login.
- **Expected Result:** Login is rejected and a required username error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 3. Logout Module

### TC_LOGOUT_001 – Logout successfully

- **Preconditions:** User has successfully logged in.
- **Steps:**
  1. Open the navigation menu.
  2. Click Logout.
- **Expected Result:** User is logged out and redirected to the Login page.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_LOGOUT_002 – Access inventory page after logout

- **Preconditions:** User has logged in and then logged out.
- **Steps:**
  1. Enter the inventory URL directly in the browser.
  2. Press Enter.
- **Expected Result:** User cannot access the protected inventory page without logging in.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 4. Product Module

### TC_PRODUCT_001 – Display product list

- **Preconditions:** User has successfully logged in.
- **Steps:**
  1. Open the Products page.
  2. Observe the product list.
- **Expected Result:** The product list is displayed with product names, images, descriptions, and prices.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_PRODUCT_002 – Verify product name and price

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Observe the displayed product names.
  2. Observe the displayed product prices.
- **Expected Result:** Product names and prices are displayed correctly and correspond to each product.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_PRODUCT_003 – View product details

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Click a product name.
  2. Observe the product details page.
- **Expected Result:** The selected product's name, description, price, and image are displayed correctly.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_PRODUCT_004 – Verify product images

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Observe all displayed product images.
  2. Check whether each image corresponds to its product.
- **Expected Result:** Product images are displayed correctly without missing or broken images.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 5. Sorting Module

### TC_SORT_001 – Sort products by price (Low to High)

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Open the sorting dropdown.
  2. Select Price (low to high).
  3. Observe product prices.
- **Expected Result:** Products are arranged in ascending order of price.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_SORT_002 – Sort products by price (High to Low)

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Open the sorting dropdown.
  2. Select Price (high to low).
  3. Observe product prices.
- **Expected Result:** Products are arranged in descending order of price.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_SORT_003 – Sort products by name (A to Z)

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Open the sorting dropdown.
  2. Select Name (A to Z).
  3. Observe product names.
- **Expected Result:** Products are arranged alphabetically from A to Z.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_SORT_004 – Sort products by name (Z to A)

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Open the sorting dropdown.
  2. Select Name (Z to A).
  3. Observe product names.
- **Expected Result:** Products are arranged alphabetically from Z to A.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 6. Shopping Cart Module

### TC_CART_001 – Add one product to cart

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Select one product.
  2. Click Add to cart.
  3. Observe the shopping cart badge.
- **Expected Result:** The selected product is added to the cart and the cart badge displays 1.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CART_002 – Add multiple products to cart

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Add the first product to the cart.
  2. Add a second different product.
  3. Open the shopping cart.
- **Expected Result:** Both selected products are displayed in the shopping cart.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CART_003 – Remove product from cart

- **Preconditions:** Shopping cart contains at least one product.
- **Steps:**
  1. Open the shopping cart.
  2. Click Remove on a selected product.
- **Expected Result:** The selected product is removed from the cart and the cart quantity is updated.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CART_004 – Verify cart quantity

- **Preconditions:** User is on the Products page.
- **Steps:**
  1. Add two different products to the cart.
  2. Observe the cart badge.
- **Expected Result:** The cart badge displays 2.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CART_005 – Verify product information in cart

- **Preconditions:** Shopping cart contains selected products.
- **Steps:**
  1. Open the shopping cart.
  2. Observe product names, descriptions, and prices.
  3. Compare the information with the selected products.
- **Expected Result:** Product information in the cart matches the selected products.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 7. Checkout Module

### TC_CHECKOUT_001 – Checkout with valid information

- **Preconditions:** User has logged in and the cart contains at least one product.
- **Test Data:** Trang / Pham / 100000
- **Steps:**
  1. Open the shopping cart.
  2. Click Checkout.
  3. Enter First Name.
  4. Enter Last Name.
  5. Enter Postal Code.
  6. Click Continue.
- **Expected Result:** User is redirected to the Checkout Overview page.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CHECKOUT_002 – Checkout with empty first name

- **Preconditions:** User is on the Checkout Information page.
- **Test Data:** Empty First Name / Pham / 100000
- **Steps:**
  1. Leave First Name empty.
  2. Enter Last Name and Postal Code.
  3. Click Continue.
- **Expected Result:** Checkout is rejected and a required first name error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CHECKOUT_003 – Checkout with empty last name

- **Preconditions:** User is on the Checkout Information page.
- **Test Data:** Trang / Empty Last Name / 100000
- **Steps:**
  1. Enter First Name.
  2. Leave Last Name empty.
  3. Enter Postal Code.
  4. Click Continue.
- **Expected Result:** Checkout is rejected and a required last name error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CHECKOUT_004 – Checkout with empty postal code

- **Preconditions:** User is on the Checkout Information page.
- **Test Data:** Trang / Pham / Empty Postal Code
- **Steps:**
  1. Enter First Name and Last Name.
  2. Leave Postal Code empty.
  3. Click Continue.
- **Expected Result:** Checkout is rejected and a required postal code error message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_CHECKOUT_005 – Cancel checkout

- **Preconditions:** User is on the Checkout Information page.
- **Steps:**
  1. Click Cancel.
  2. Observe the displayed page.
- **Expected Result:** User is redirected to the shopping cart page.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 8. Order Module

### TC_ORDER_001 – Verify order summary

- **Preconditions:** User is on the Checkout Overview page and the cart contains products.
- **Steps:**
  1. Observe the selected products.
  2. Check the item subtotal.
  3. Check the tax amount.
  4. Check the total amount.
- **Expected Result:** Product information and prices are displayed correctly. Item total equals the sum of product prices, and the final total equals item total plus tax.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_ORDER_002 – Complete order successfully

- **Preconditions:** User is on the Checkout Overview page with valid order information.
- **Steps:**
  1. Click Finish.
  2. Observe the order completion page.
- **Expected Result:** The order is completed successfully and the user is redirected to the Checkout Complete page.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

### TC_ORDER_003 – Verify order confirmation message

- **Preconditions:** User has completed the checkout process.
- **Steps:**
  1. Observe the Checkout Complete page.
  2. Check the confirmation message.
- **Expected Result:** A successful order confirmation message is displayed.
- **Actual Result:** To be updated after execution.
- **Status:** Not Run.

## 9. Test Execution Status Definitions

| Status | Description |
|---|---|
| Pass | Actual result matches expected result |
| Fail | Actual result does not match expected result |
| Blocked | Test cannot be executed due to an external issue or dependency |
| Not Run | Test case has not been executed yet |

## 10. Test Execution Summary

| Metric | Result |
|---|---|
| Total Test Cases | 29 |
| Passed | 0 |
| Failed | 0 |
| Blocked | 0 |
| Not Run | 29 |

**Note:** Execution results must be updated after actually performing each test case. Do not mark a test case as Pass or Fail before execution.
