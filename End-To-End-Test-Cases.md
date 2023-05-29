## Summary

This section has the test cases for the Full Flow. We decided only to go with the Happy Path on this case, since the unhappy paths would be caught by a smaller and simpler number of tests (also automated). The Happy path flow, consists of logging in successfully, validating the base state of the inventory page and then interacting with the filter. After validating the filter works as intended, we add 2 items to the bag, remove 1 and then add 2 more. After that, we go into an item detail page, where we add it and remove it from the cart. Then we move along to the cart, where we remove 1 more item and move onto the checkout part. We fill the forms correctly and proceed until the purchase was completed successfuly.

Note: The total price sum and taxes and other values are added together to see if the numbers add up correctly.

## Testing Techniques Used

The following testing techniques were used for these scenarios:
* Equivalence Partitioning
* Decision Table Testing
* State Transition Testing
* Error Guessing

## State Diagram

![e2e drawio](https://github.com/josetaveiragomes/challenge/assets/103735071/f03c7ec8-6fb2-43bf-be9b-4de454f40420)

# Full flow

For all the flows on this page, we will be using 3 users.

## Happy Path

Pre-requirements: 
* We are not logged in and in the Login Page
* All actions should not take longer than 5 seconds (non functional requirements)
* We will run this test 3 times, each for each user (`standard_user`, `problem_user` and `performance_glitch_user`)

Tests covered in this flow:
* [Login with standard user](https://github.com/josetaveiragomes/challenge/wiki/Login-Test-Cases#scenario-login-button-state)
* [Filter Options](https://github.com/josetaveiragomes/challenge/wiki/Filter-Test-Cases#scenario-outline-filter-options)
* [Inventory base state](https://github.com/josetaveiragomes/challenge/wiki/Inventory-Test-Cases#scenario-inventory-base-state)
* [Inventory add one item](https://github.com/josetaveiragomes/challenge/wiki/Inventory-Test-Cases#scenario-inventory-add-one-item)
* [Inventory remove one item](https://github.com/josetaveiragomes/challenge/wiki/Inventory-Test-Cases#scenario-inventory-remove-one-item)
* [Item base state](https://github.com/josetaveiragomes/challenge/wiki/Item-Test-Cases#scenario-item-base-state)
* [Item add one item](https://github.com/josetaveiragomes/challenge/wiki/Item-Test-Cases#scenario-item-add-one-item)
* [Item remove one item](https://github.com/josetaveiragomes/challenge/wiki/Item-Test-Cases#scenario-item-remove-one-item)
* [Cart remove item](https://github.com/josetaveiragomes/challenge/wiki/Cart-Test-Cases#scenario-cart-remove-item)
* [Cart has one item](https://github.com/josetaveiragomes/challenge/wiki/Cart-Test-Cases#scenario-cart-has-one-item)
* [Checkout Step One base state](https://github.com/josetaveiragomes/challenge/wiki/Checkout-Test-Cases#scenario-checkout-step-one-base-state)
* [Checkout Step Two base state](https://github.com/josetaveiragomes/challenge/wiki/Checkout-Test-Cases#scenario-checkout-step-two-base-state)
* [Checkout Step Complete base state](https://github.com/josetaveiragomes/challenge/wiki/Checkout-Test-Cases#scenario-checkout-step-complete-base-state)


| Action | Data | Result |
| ------ | ---- | ------ |
| Log in with user | Use one of the three users | Log in is successful |
| Change the filter | Name (Z to A) | The items should be in reverse alphabetical order |
| Add one item to the cart | Sauce Labs Onesie | Item will be added successfully in the cart with total of 1 |
| Add one item to the cart | Sauce Labs Fleece Jacket | Item will be added successfully in the cart with total of 2 |
| Remove one item from the cart | Sauce Labs Fleece Jacket | Item will be removed successfully from the cart with total of 1 |
| Add one item to the cart | Sauce Labs Fleece Jacket | Item will be added successfully in the cart with total of 2 |
| Add one item to the cart | Sauce Labs Bike Light | Item will be added successfully in the cart with total of 3 |
| Open the item detail page | Sauce Labs Bolt T-Shirt | Item detail page for this item is shown: <ul><li>Image</li><li>Title</li><li>Description</li><li>Price</li><li>Add to Cart button</li></ul> |
| Add one item to the cart | Sauce Labs Bolt T-Shirt | Item will be added successfully in the cart with total of 4 |
| Remove one item from cart | Sauce Labs Bolt T-Shirt | Item will be removed successfully from the cart with total of 3 |
| Open the Cart Page | | The Cart Page should be open with 3 items in the list: <ul><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Fleece Jacket'</li><li>Item: 'Sauce Labs Bike Light'</li></ul> |
| Remove one item | Sauce Labs Fleece Jacket | Item will be removed successfully and the item total should be 2: <ul><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Bike Light'</li></ul> |
| Press the Checkout button | | The Checkout step one Page should be open |
| Add the personal information | <ul><li>First Name: Jose</li><li>Last Name: Taveira</li><li>Zip Code: 4000-101</li></ul> | Information added successfully |
| Press the Continue button | | The Checkout step two Page should be open with: <ul><li>Item List</li><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Bike Light'</li><li>Payment Information</li><li>Shipping Information</li><li>Price Total</li></ul>|
| Press the Finish button | | The Checkout complete Page should be open and the purchase successful |
| Press the Back Home button | | The Inventory Page should be open and no items are in the Cart |