# Payment flows

## New User, never logged in

1. Choose an email address that you know doesn't exist (or delete one that was created in Auth0)
2. Create an upcoming class only (no user associated) by running util.py's create_test_data_session_in_5_days()
3. Go to codinginenglish.com, click on Upcoming Sessions. You will see the upcoming session 5 days out from "now"
4. Click "Register"
5. Fill out any first name and last name (remember these or write them down), use the Stripe test debit card 4242424242424242. Any expiration date in the future and any CVC and zip. 
6. Enter your email address

Assert that you receive the "Purchase was successful!" message.

Assert that you receive an email to the email address you specified. Make sure it has a link in it for account creation. It should look like this:

```
Please create your account as soon as possible by clicking the below link:

https://login.codinginenglish.com/u/reset-password?ticket=<some string of characters#
```

7. Click on the link in the email and set the password.
8. Click on "back to sites"
9. Login with your password.
10. Go to "My Dashboard"
11. Assert that you have the class that you purchased