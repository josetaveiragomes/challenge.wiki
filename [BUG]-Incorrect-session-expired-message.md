## Steps to Reproduce

1. Login in the app using the 'standard_user'
2. Wait for at least 10 minutes (or edit the cookie value to a time in the past)
3. Try navigating to the Cart page (for e.g.)

## Expected Behaviour

The user should be logged out with a clear message: `Session expired, please log in again.`

## Actual Behaviour

The user is logged out but the message presented is not very clear: `Epic sadface: You can only access '/**.html' when you are logged in.`

## Evidence

![image](https://github.com/josetaveiragomes/challenge/assets/103735071/fd232ca9-b293-4ef4-8db7-7ce9e1720df0)
