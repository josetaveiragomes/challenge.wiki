# Feature: Session

  ## Scenario: Session cookie expires

    Given the user is logged in for more than 10 minutes
    When he makes any interaction with the website
    Then he is redirected to the Login page
    And is logged out since the session expired
    And there should be a message stating: 'Session expired, please log in again.'

  ## Scenario: Cart is saved when session expires

    Given the user was logged out due to cookie expiration
    And he had items in his cart
    When he logs back in
    Then the items he had in his cart should still be there