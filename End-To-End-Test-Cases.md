# Full flow

For all the flows in this page, we will be using 3 users.

## Happy Path

Pre-requirements: 
* We are not logged in and in the Login Page
* We will run this test 3 times, each for each user (`standard_user`, `problem_user` and `performance_glitch_user`)


| Action | Data | Result |
| ------ | ---- | ------ |
| Log in with user | Use one of the three users | Log in is successful |
| Change the filter | Filter option: Name (Z to A) | The items should be in reverse alphabetical order |
| Add one item to the cart | Item: 'Sauce Labs Onesie' | Item will be added successfully in the cart with total of 1 |
| Add one item to the cart | Item: 'Sauce Labs Fleece Jacket' | Item will be added successfully in the cart with total of 2 |
| Add adds one item to the cart | Item: 'Sauce Labs Bike Light' | Item will be added successfully in the cart with total of 3 |
| Open the Cart Page | | The Cart Page should be open with 3 items in the list: <ul><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Fleece Jacket'</li><li>Item: 'Sauce Labs Bike Light'</li></ul> |
| Remove one item | Item: 'Sauce Labs Fleece Jacket' | Item will be removed successfully and the item total should be 2: <ul><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Bike Light'</li></ul> |
| Press the Checkout button | | The Checkout step one Page should be open |
| Add the personal information | <ul><li>First Name: Jose</li><li>Last Name: Taveira</li><li>Zip Code: 4000-101</li></ul> | Information added successfully |
| Press the Continue button | | The Checkout step two Page should be open with: <ul><li>Item List</li><li>Item: 'Sauce Labs Onesie' </li><li>Item: 'Sauce Labs Bike Light'</li><li>Payment Information</li><li>Shipping Information</li><li>Price Total</li></ul>|
| Press the Finish button | | The Checkout complete Page should be open and the purchase successful |
| Press the Back Home button | | The Inventory Page should be open and no items are in the Cart |