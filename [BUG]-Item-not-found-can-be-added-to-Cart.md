## Steps to Reproduce

1. Login in the app using the 'problem_user'
2. Open the item `Sauce Labs Fleece Jacket`
3. Add the item to the cart
4. Try to open the cart

## Expected Behaviour

The item should not be added to cart, since the item is an `ITEM NOT FOUND` and therefore the `Add to cart` button should either not be present or disabled to prevent wrong applicational states.

## Actual Behaviour

This item is broken, it says `ITEM NOT FOUND` and it has a square root of a negative as price and the `Add to cart` button is enabled. When adding this item to the cart if we try to open the cart it will not open due to the nature of this item.

## Evidence

![image](https://github.com/josetaveiragomes/challenge/assets/103735071/2852e1e1-c18f-4890-8187-856a69ed217d)
