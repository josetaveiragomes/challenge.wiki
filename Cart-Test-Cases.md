## Summary

This section has the test cases for the Cart Page. There are several actions we can perform here:
* Remove Item
* Change Item quantity
* Open Item
* Go back to Inventory Page
* Proceed to checkout

We should also test the base state, which in this particular case, does not have a proper placeholder or message for an empty cart state.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* State Transition Testing

## State Diagram

![cart drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/82134939-3678-43cd-961f-6075f7730907)

# Feature: Cart

  ## Scenario: Cart base state
    Given the standard_user is logged in
    When the user navigates to the Cart page
    Then the Cart button should not have a badge with the number of items
    And there should be no items in the Cart
    And the Checkout button should be disabled
    And the Continue Shopping button should be enabled
    And there should be a placeholder stating: 'No items in your cart'
    And the secondary header should display 'Your Cart' for title

  ## Scenario: Cart continue shopping button
    Given the standard_user is logged in
    And on the Cart Page
    When the user presses the Continue Shopping Icon
    Then he should be redirected to the Inventory Page

  ## Scenario: Cart remove item
    Given the standard_user is logged in
    And on the Cart Page with one item
    When the user presses the Remove button for the item
    Then the item should be removed form the cart
    And the Cart button should not have a badge with the number of items
    And there should be no items in the Cart
    And the Checkout button should be disabled
    And the Continue Shopping button should be enabled
    And there should be a placeholder stating: 'No items in your cart'
    And the secondary header should display 'Your Cart' for title

  ## Scenario: Cart has one item
    Given the standard_user is logged in
    And on the Inventory Page with one item in the cart
    When the user presses the Cart Icon
    Then he should be redirected to the Cart Page
    And the Cart button should have a badge with the number of items (1)
    And the item should have the correct information (quantity, name, description, price, visible remove button)
    And the Checkout button should be enabled
    And the Continue Shopping button should be enabled
    And the secondary header should display 'Your Cart' for title

  ## Scenario: Cart change item quantity
    Given the standard_user is logged in
    And on the Cart Page with one item
    When the user changes the quantity of the item to 5
    Then the item quantity should be updated accordingly
    And the Cart button should have a badge with the number of items (5)
    And the item should have the correct information (quantity, name, description, price, visible remove button)
    And the Checkout button should be enabled
    And the Continue Shopping button should be enabled
    And the secondary header should display 'Your Cart' for title