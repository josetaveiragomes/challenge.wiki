## Summary

This section has the test cases for the filter component, which is not a page, but is used only in the Inventory Page. There are a total of four possible filters with a default one:
* Name (A to Z) (Default)
* Name (Z to A) 
* Price (low to high)
* Price (high to low)

We should test all four different options and check if the items are ordered accordingly.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Decision Table Testing

# Feature: Filter

  ## Scenario Outline: Filter options
    Given the standard_user is logged in
    And on the Inventory Page
    When he changes the filter to <Option>
    Then the items should be in <Order> order

  Examples:
  | Option              | Order                |
  | ------------------- | -------------------- |
  | Name (A to Z)       | Alphabetical         |
  | Name (Z to A)       | Reverse Alphabetical |
  | Price (low to high) | Ascending Price      |
  | Price (high to low) | Descending Price     |