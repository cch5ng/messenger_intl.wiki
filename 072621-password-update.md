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

* X-update the user table
   * store unique id to use in the url for updating a password
   * store date/time for when the unique id should expire

   * db changes require updates in 2-3 places
      * update the model definition
      * dropped the existing users table data (local test instance)
      * TODO drop users table data (heroku instance)

* X-HTTP post to save the user table > url unique id and url expiration date/time

* X-make a SendGrid API call to deliver the email (similar to the call used in the invitation email process except the message needs to be different)

   * X-not sure what to return on success/error

* X-HTTP put request to update the user password (this should also clear the url unique id and url expiration date/time)
   * if user tries to put and the url has already expired, this should result in an error message

   * X-need to figure out return for success/error

## FE

* form get user email

   * layout should look similar to login

   * rethink the custom hook, useForm; right now I think it is only shared between the login and register views; the only difference between it and the passwordChange forms would be (1 init formValues states and 2 what needs to get validated)

   * https://reactjs.org/docs/hooks-custom.html

* form reset password (password, confirm password)

* to login (existing component)

------

## issues

* currently sendgrid gives unauthorized error; check if TOS changed or ran up on some rate limit or need to reregister the email address; the email was probably deactivated from non use

## resc

```
() => Date.now() + 24*60*60*1000
```

https://stackoverflow.com/questions/29899208/mongoose-date-field-set-default-to-date-now-n-days

https://docs.mongodb.com/realm/mongodb/actions/collection.findOneAndUpdate/

------

## questions

* unclear how to read the open api spec

https://spec.openapis.org/oas/latest.html#response-object-examples
