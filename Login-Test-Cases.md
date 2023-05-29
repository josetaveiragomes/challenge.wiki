## Summary

This section has the test cases for the Login Page. There are several test scenarios for this Page, we can either log in successfully or not. In case of a failed login we should check to see if the correct message is being shown. There are several error cases (for e.g.):
* Missing Username
* Missing Password
* Lockedout User
* Wrong Credentials

So taking this into account we could have at least 5 different tests. I added an extra test to check the login button state, but it is debatable if it should be a test case or not since it will depend on qhat the requirements are.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Equivalence Partitioning
* Decision Table Testing
* State Transition Testing

## State Diagram

![login drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/4142475c-09a8-46fb-99ce-98abf01fae8b)

# Feature: Login

  ## Scenario: Login button state

    Given the user is in the Login Page
    When he uses any username
    And he uses any password
    Then the Login button should become enabled

  ## Scenario: Login with standard user

    Given the user is in the Login Page
    When he uses 'standard_user' as username
    And uses 'secret_sauce' as a password
    And presses the Login button
    Then he should have logged in successfully
    And should be redirected to the Inventory Page

  ## Scenario Outline: Login with invalid user

    Given the user is in the Login Page
    When he uses <Username> as username
    And uses <Password> as a password
    And presses the Login button
    Then he should have not logged in
    And there should be an error message stating: <Message>

  Examples:
  | Username        | Password     | Message                                                                    |
  | --------------- | ------------ | -------------------------------------------------------------------------- |
  | locked_out_user | secret_sauce | Epic sadface: Sorry, this user has been locked out.                        |
  | invalid_user    | secret_sauce | Epic sadface: Username and password do not match any user in this service  |
  |                 | secret_sauce | Epic sadface: Username is required                                         |
  | invalid_user    |              | Epic sadface: Password is required                                         |