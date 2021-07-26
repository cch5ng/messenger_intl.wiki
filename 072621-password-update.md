## requirements for password update feature

from issue 139


on login comp, forgot password link is inactive

------

link should go to form with email input field

save should trigger sending email to user with url for password change (needs unique id in url for user)

   * unique id should be set in the database for the user (also it should have an expiration)

url view should allow setting password and require confirming password (rather not hide the actual values from user)

   * 

save should redirect to login view

## BE

* update the user table
   * store unique id to use in the url for updating a password
   * store date/time for when the unique id should expire

   * db changes require updates in 2-3 places
      * scripts used to define schemas
      * update the current test db manually
      * update the current prod db manually

* HTTP post to save the user table > url unique id and url expiration date/time

* make a SendGrid API call to deliver the email (similar to the call used in the invitation email process except the message needs to be different)

* HTTP put request to update the user password (this should also clear the url unique id and url expiration date/time)
   * if user tries to put and the url has already expired, this should result in an error message

## FE

* form get user email

* form reset password (password, confirm password)

* to login (existing component)

------

## resc

```
() => Date.now() + 24*60*60*1000
```

https://stackoverflow.com/questions/29899208/mongoose-date-field-set-default-to-date-now-n-days
