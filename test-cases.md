## user

### X-registration

* required fields data has been sent

* password/confirm password are matching

* email valid

* password valid



### X-login

* invalid user (not registered)

* empty email

* invalid email (format)

* password empty

* jwt returned

### X-misc user

   * referral id

   * language

   * register with referral id

## invitations

   * add logic to clear created invitations after test

   * create a test email for sending test emails; set up some kind of script so once a week maybe its inbox gets cleared (don't want to overflow the storage)

   * need to set up various accounts for testing

      * create 2 registered users => try to post invitation

         * pass if there is no existing invitation

         * fail if there is an existing invitation

      * create 3 registered users => try to post invitation
         * pass if there is no existing invitation

         * fail if there is an existing invitation

      * create 1 registered user, try to post invitation to an email of non registered user (do I have a test email)
         * pass if there is no existing invitation

         * fail if there is an existing invitation

      * create 1 registered user, try to post invitation to 2 emails of non registered user (do I have a test email)
         * pass if there is no existing invitation

         * fail if there is an existing invitation

      * create 3 registered users => try to post invitation (2 internal + 2 emails of non registered users)
         * pass if there is no existing invitation

         * fail if there is an existing invitation

   * send invitation to user

      * X-email array (recipients) should not be empty

      * email array (recipients); all values should be valid emails

      * email + internal

      * internal

      * email

   * get invitations sent to user

   * get invitations sent by user

   * get user contacts

   * accept invitation

   * reject invitation


## conversations