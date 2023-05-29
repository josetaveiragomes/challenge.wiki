## Summary

This section has the test cases for the Session itself, which is not a page. After 10 minutes the cookie expires and we are automatically logged out when we try to perform an action which requires us to be logged in. We should note that, the items in the cart are saved between sessions.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* State Transition Testing
* Error Guessing

## State Diagram

![session drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/ca7f856c-c959-451c-9fda-5a78903b4864)

# Feature: Session

  ## Scenario: Session cookie expires

    Given the user is logged in for more than 10 minutes
    When he makes any interaction with the website (that requires the user to be logged in e.g. Open the Cart)
    Then he is redirected to the Login page
    And is logged out since the session expired
    And there should be a message stating: 'Session expired, please log in again.'

  ## Scenario: Cart is saved when session expires

    Given the user was logged out due to cookie expiration
    And he had items in his cart
    When he logs back in
    Then the items he had in his cart should still be there