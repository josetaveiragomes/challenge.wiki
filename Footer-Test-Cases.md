## Summary 

This section has the test cases for the Footer component, which is not a page, but is commonly present in several pages. There are three interactions we can do on the footer, which are the following:
* Open Twitter for saucelabs
* Open Facebook for saucelabs
* Open LinkedIn for saucelabs

It's just simple url redirects but should guarantee the user is going to the correct place, nonetheless.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Decision Table Testing

# Feature: Footer social links

  ## Scenario Outline: Social links redirect
    Given the standard_user is logged in
    And on the Inventory Page
    When he presses the <Icon> icon in the footer
    Then he should be redirected to <Url>

  Examples:
  | Icon     | Url                                          |
  | -------- | -------------------------------------------- |
  | Twitter  | https://twitter.com/saucelabs                |
  | Facebook | https://www.facebook.com/saucelabs           |
  | LinkedIn | https://www.linkedin.com/company/sauce-labs/ |