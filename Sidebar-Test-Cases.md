Summary
This section has the test cases for the Sidebar component, which is not a page, but is commonly present in several pages. There are four interactions we can do on the sidebar, which are the following:
* Use the `All Items` Option
* Use the `About` Option
* Use the `Logout` Option
* Use the `Reset App State` Option

They are pretty self explanatory, the first three redirect you either to the Inventory Page, the About saucelabs page or logs you out to the Login Page. However, the last one is different in this aspect and performs more interactions, for example, it empties the cart, resets the filter, etc. meaning it should put the app back in the initial state.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Decision Table Testing

# Feature: Sidebar links

  ## Scenario Outline: Sidebar redirect capabilites
    Given the standard_user is logged in
    And the sidebar is open
    When he presses the <Option>
    Then he should be redirected to <Url>

  Examples:
  | Option     | Url                                     |
  | --------- | ---------------------------------------- |
  | All Items | https://www.saucedemo.com/inventory.html |
  | About     | https://saucelabs.com/                   |
  | Logout    | https://www.saucedemo.com/               |

  ## Scenario: Sidebar reset app state option
    Given the standard_user is logged in
    And the sidebar is open
    And the filter is in `Name (Z to A)` state
    And there is one item in the cart
    When he presses the 'Reset App State'
    Then the cart should be empty
    And the user should be redirected to the Inventory Page
    And the listed items should all have the 'Add to cart' button displayed
    And the filter used should change back to the 'Name (A to Z)'
    