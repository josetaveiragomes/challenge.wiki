## Summary

This section has the test cases for the Checkout Page (from One to Two to Complete). The Checkout Page Two and Complete Page are pretty straight forward, with almost no logic to test, only the base state as well as correct displayed information. As for Checkout Page One, we have to fill a form, which depending on the values used, may or may not trigger an error. Those cases are:
* Invalid First Name
* Invalid Last Name
* Invalid Postal Code
* Empty First Name
* Empty Last Name
* Empty Postal Code

These cases should display an error message when attemping to continue the flow. However, some are accepted (wrongly).

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Equivalence Partitioning
* Decision Table Testing
* State Transition Testing
* Error Guessing

## State Diagram

![checkout drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/e97a9147-2b99-4d44-9ade-24c8ac0bab2d)

# Feature: Checkout Step One

  ## Scenario: Checkout Step One base state
    Given the standard_user is logged in
    And on the Cart Page with one item
    When the user presses the Checkout button
    Then he should be redirected to the Checkout Step One Page
    And there should be an empty First Name text field
    And there should be an empty Last Name text field
    And there should be an empty Zip/Postal Code text field
    And there should be a Cancel button
    And there should be a Continue button
    And the secondary header should display 'Checkout: Your Information' for title

  ## Scenario Outline: Checkout Step One empty fields
    Given the standard_user is logged in
    And on the Checkout Step One Page
    When the user leaves the <Field> text area blank
    And fills the remaning fields correctly
    And the user presses the Continue button
    Then an error message is displayed with: <Message>

  Examples:
  | Field           | Message                        |
  | --------------- | ------------------------------ |
  | first name      | Error: First Name is required  |
  | last name       | Error: Last Name is required   |
  | zip/postal code | Error: Postal Code is required |

  ## Scenario Outline: Checkout Step One invalid values
    Given the standard_user is logged in
    And on the Checkout Step One Page
    When the user types in <Value> in the <Field> text area
    And fills the remaning fields correctly
    And the user presses the Continue button
    Then an error message is displayed with: <Message>

    Examples:
  | Value   | Field           | Message                        |
  | ------- | --------------- | ------------------------------ |
  | 12345   | first name      | Error: Invalid First Name      |
  | 12345   | last name       | Error: Invalid Last Name       |
  | batatas | zip/postal code | Error: Invalid Zip Postal Code |

# Feature: Checkout Step Two

  ## Scenario: Checkout Step Two base state
    Given the standard_user is logged in
    And on the Checkout Step One with one item
    When the user presses the Continue button
    Then he should be redirected to the Checkout Step Two Page
    And there should only be one item in the item list
    And there should be the payment information section with the payment method selected
    And there should be the shipping information section with the shipping method selected
    And there should be the price total section displaying the item total and the tax
    And there should be the total final value which is the sum of the listing in the Price Total section
    And there should be a Cancel button
    And there should be a Finish button
    And the secondary header should display 'Checkout: Overview' for title

# Feature: Checkout Complete

  ## Scenario: Checkout Step Complete base state
    Given the standard_user is logged in
    And on the Checkout Step Two with one item
    When the user presses the Finish button
    Then he should be redirected to the Checkout Step Complete Page
    And a big green check mark icon should be displayed
    And a big message stating: 'Thank you for your order!' should be displayed
    And a small message stating: 'Your order has been dispatched, and will arrive just as fast as the pony can get there!' should be displayed
    And there should be a Back Home button
    And the secondary header should display 'Checkout: Complete!' for title