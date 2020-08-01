## observations

* when there are a series of unexpected 401 errors, I think generally these are due to either network disconnect or timing issues waiting on multiple async requests (especially during the setup function)... might need to separate tests into smaller suites in order to reduce timing issues which cause large groups of tests to fail

## resc

https://stackoverflow.com/questions/28725955/how-do-i-test-a-single-file-using-jest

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

   * X-add logic to clear created invitations after test

   * X-create a test email for sending test emails; set up some kind of script so once a week maybe its inbox gets cleared (don't want to overflow the storage)

   * X-need to set up various accounts for testing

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

      * X-email array (recipients); all values should be valid emails

      * X-email + internal

      * X-internal

      * X-email

   * X-get invitations sent by user

   * X-get invitations sent to user

   * X-accept invitation

   * X-reject invitation

   * get user contacts

## conversations

   * post conversation

      * 2 users (fail if users not contacts)

      * 2 users (pass if users are contacts, no message sent); case where conversation started by clicking on an existing contact

      * `> 2 users` (fail if users not all contacts)

      * `> 2 users` (pass users all contacts and conversation is new; send message)

      * `> 2 users` (pass users all contacts and conversation exists; send message)

   * get conversation

      * get for user

      * get for conversation id (not sure how to automate this) ... probably in set up need to go through registration, login, invitation send/accept, post conversation, get user conversations