
# TEST CASES – E-COMMERCE WEBSITE

**Website:** https://www.saucedemo.com/

**Test Data:**
- Valid Username: standard_user
- Valid Password: secret_sauce

## 1. LOGIN MODULE

### TC_LOGIN_001 – Login with valid credentials

- Preconditions: User is on Login page.
- Steps:
  1. Enter valid username.
  2. Enter valid password.
  3. Click Login.
- Expected Result: User successfully logs in and is redirected to Products page.

### TC_LOGIN_002 – Login with invalid username

- Preconditions: User is on Login page.
- Steps:
  1. Enter invalid username.
  2. Enter valid password.
  3. Click Login.
- Expected Result: Error message is displayed.

### TC_LOGIN_003 – Login with invalid password

- Preconditions: User is on Login page.
- Steps:
  1. Enter valid username.
  2. Enter invalid password.
  3. Click Login.
- Expected Result: Error message is displayed.

### TC_LOGIN_004 – Login with empty username

- Steps:
  1. Leave username empty.
  2. Enter valid password.
  3. Click Login.
- Expected Result: Required username error is displayed.

### TC_LOGIN_005 – Login with empty password

- Steps:
  1. Enter valid username.
  2. Leave password empty.
  3. Click Login.
- Expected Result: Required password error is displayed.

### TC_LOGIN_006 – Login with both fields empty

- Steps:
  1. Leave username and password empty.
  2. Click Login.
- Expected Result: Required username error is displayed.

## 2. LOGOUT MODULE

### TC_LOGOUT_001 – Logout successfully

- Preconditions: User has logged in.
- Steps:
  1. Open menu.
  2. Click Logout.
- Expected Result: User is redirected to Login page.

### TC_LOGOUT_002 – Access inventory after logout

- Preconditions: User has logged in and then logged out.
- Steps:
  1. Enter the inventory URL directly.
- Expected Result: User cannot access the protected inventory page without logging in.

## 3. PRODUCT MODULE

### TC_PRODUCT_001 – Display product list

- Preconditions: User has logged in.
- Steps:
  1. Open Products page.
- Expected Result: Product list is displayed.

### TC_PRODUCT_002 – Verify product name and price

- Steps:
  1. Observe product names.
  2. Observe product prices.
- Expected Result: Product names and prices are displayed correctly.

### TC_PRODUCT_003 – View product details

- Steps:
  1. Click a product name.
- Expected Result: Product detail page is displayed.

### TC_PRODUCT_004 – Verify product images

- Steps:
  1. Open Products page.
  2. Observe product images.
- Expected Result: Product images are displayed.

## 4. SORTING MODULE

### TC_SORT_001 – Sort price low to high

- Steps:
  1. Open Products page.
  2. Select Price (low to high).
- Expected Result: Products are sorted from lowest to highest price.

### TC_SORT_002 – Sort price high to low

- Steps:
  1. Open Products page.
  2. Select Price (high to low).
- Expected Result: Products are sorted from highest to lowest price.

### TC_SORT_003 – Sort name A to Z

- Steps:
  1. Open Products page.
  2. Select Name (A to Z).
- Expected Result: Products are sorted alphabetically.

### TC_SORT_004 – Sort name Z to A

- Steps:
  1. Open Products page.
  2. Select Name (Z to A).
- Expected Result: Products are sorted in reverse alphabetical order.

## 5. SHOPPING CART MODULE

### TC_CART_001 – Add one product to cart

- Steps:
  1. Open Products page.
  2. Click Add to cart on one product.
- Expected Result: Product is added to cart and cart badge displays 1.

### TC_CART_002 – Add multiple products

- Steps:
  1. Add two different products.
  2. Open shopping cart.
- Expected Result: Both products are displayed in cart.

### TC_CART_003 – Remove product from cart

- Preconditions: Cart contains at least one product.
- Steps:
  1. Open shopping cart.
  2. Click Remove.
- Expected Result: Selected product is removed.

### TC_CART_004 – Verify cart quantity

- Steps:
  1. Add two products.
  2. Observe cart badge.
- Expected Result: Cart badge displays 2.

### TC_CART_005 – Verify cart information

- Preconditions: Cart contains products.
- Steps:
  1. Open shopping cart.
  2. Observe product information.
- Expected Result: Product names and prices match selected products.

## 6. CHECKOUT MODULE

### TC_CHECKOUT_001 – Checkout with valid information

- Preconditions: Cart contains at least one product.
- Steps:
  1. Open shopping cart.
  2. Click Checkout.
  3. Enter First Name.
  4. Enter Last Name.
  5. Enter Postal Code.
  6. Click Continue.
- Expected Result: Checkout overview page is displayed.

### TC_CHECKOUT_002 – Checkout with empty first name

- Steps:
  1. Open checkout information page.
  2. Leave First Name empty.
  3. Enter Last Name and Postal Code.
  4. Click Continue.
- Expected Result: Required first name error is displayed.

### TC_CHECKOUT_003 – Checkout with empty last name

- Steps:
  1. Leave Last Name empty.
  2. Enter First Name and Postal Code.
  3. Click Continue.
- Expected Result: Required last name error is displayed.

### TC_CHECKOUT_004 – Checkout with empty postal code

- Steps:
  1. Enter First Name and Last Name.
  2. Leave Postal Code empty.
  3. Click Continue.
- Expected Result: Required postal code error is displayed.

### TC_CHECKOUT_005 – Cancel checkout

- Steps:
  1. Open checkout information page.
  2. Click Cancel.
- Expected Result: User returns to shopping cart.

## 7. ORDER MODULE

### TC_ORDER_001 – Verify order summary

- Preconditions: User is on Checkout Overview page.
- Steps:
  1. Observe selected products.
  2. Observe item total, tax and total.
- Expected Result: Order summary information is displayed correctly.

### TC_ORDER_002 – Complete order successfully

- Preconditions: User is on Checkout Overview page.
- Steps:
  1. Click Finish.
- Expected Result: Order completion page is displayed.

### TC_ORDER_003 – Verify confirmation message

- Preconditions: Order has been completed.
- Steps:
  1. Observe confirmation page.
- Expected Result: Order confirmation message is displayed.

