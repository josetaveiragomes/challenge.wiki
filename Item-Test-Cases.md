## Summary

This section has the test cases for the Item Page. The interactions that can be done in this page are quite limited. We can add an item to the cart, remove an item from the cart. We should also take into consideration that this page has a base state we should also test (correct information displayed, title, description, price and so on).

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* State Transition Testing

## State Diagram

![item drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/8c1768ec-e55d-42a2-b27d-adea0e66a264)

# Feature: Item

  ## Scenario: Item base state
    Given the standard_user is logged in
    And on the Inventory page
    When the user selects an item
    Then he should be redirected to the item page
    And each item should have an appropriate title
    And each item should have an appropriate description
    And each item should have an appropriate price
    And each item should have the image related with itself
    And there should be a button for interacting with the item (Add/Remove)
    And the secondary header should display 'Back to Products' for title

  ## Scenario: Item add one item
    Given the standard_user is logged in
    And on the Item Page
    When the user presses the Add to Cart button of the item
    Then the Cart button should have a badge with an incremented value
    And the Add to Cart button for the item should now be a Remove button

  ## Scenario: Item remove one item
    Given the standard_user is logged in
    And on the Item Page
    When the user presses the Remove button of the item
    Then the Cart button should have a badge with an decremented value
    And the Remove button for the item should now be a Add to Cart button