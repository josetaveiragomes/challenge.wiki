# Full flow

For all the flows in this page, we will be using 3 users.

## Happy Path

Pre-requirements: 
* We are not logged in and in the Login Page
* We will run this test 3 times, each for each user (`standard_user`, `problem_user` and `performance_glitch_user`)


| Action | Data | Result |
| ------ | ---- | ------ |
| Log in with user | Use one of the three users | User logs in successfully |
| Add one item to the cart | Item: 'Sauce Labs Onesie' | Item will be added successfully in the cart with total of 1 |
| Add one item to the cart | Item: 'Sauce Labs Fleece Jacket' | Item will be added successfully in the cart with total of 2 |
| Add adds one item to the cart | Item: 'Sauce Labs Bike Light' | Item will be added successfully in the cart with total of 3 |
| Open the Cart Page | | The Cart Page should be open with 3 items in the list |
| Remove one item | Item: 'Sauce Labs Fleece Jacket' | Item will be removed successfully and the item total should be 2 |