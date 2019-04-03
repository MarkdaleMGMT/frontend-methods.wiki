Since users can only sign up through the dashboard with a referral code, we must manually set up the first user. This can be done by going on phpMyAdmin with the following steps:
1. Select your database on the left panel (usually named live)
2. Select the table name user under the Table tab on the left panel
3. On the top panel click insert
4. Fill out the form with these values: username: admin, password:123, level:0, email:123, email_verify_key:123
> The rest can be left blank

5. Now click go, this will create the new user.
6. Then go to the actual dashboard and go through the sign up process and use the referral code 21232.
7. After you signed up a new user, remove the original admin user using phpMyAdmin by clicking delete on the user's row.


## Setting up an admin user
We can do this by simply heading over to the user table page on phpMyAdmin, and then find the row of the user you want to make an admin, and change their level to 0.

## Setting up a rake user
We can do this by simply heading over to the user table page on phpMyAdmin, and then find the row of the user you want to make an admin, and change their level to 0.