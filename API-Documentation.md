Foodiology's back-end is run through a Django project with multiple Django Apps.

## Account

Account is used to store and retrieve user information and user interactions with other users. The following API functions can be found in the Account app:

1. me: returns a user's unique id in the Foodiology database, the user's name, the user's email address, and the user's avatar (if provided)
2. signup: creates a user account. Requires a user to input their name, email address, and set a password (typed in twice for conformation). The account will require the user to verify their email before being activated.
3. friends: returns a user and other users that they have are Foodiology friends with.
4. editprofile: updates a user's email address or name. If the new email that a user provides is already in our database a user will be unable to update their email.
5. editpassword: updates a user's password.
6. send_friendship_request: 

