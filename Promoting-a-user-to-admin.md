In LEAD Lab, you do not "create" admin users; instead, you "promote" existing users to admin users by giving them admin privledges. (There is one exception to this rule; see [[Creating root_admin]].) This page gives step-by-step instructions for promoting a regular user to admin.

1. Ensure that the person you want to promote has a LEAD Lab account. If they do not yet have an account, you have two options:
  * Send them a registration URL and organization code, as detailed in [[User registration]]. Request that they send you their username upon completing registration.
  * Enter the registration URL into your browser, complete the registration process for them, and then send the person their username and password. Remind the user to change their password after they login.  

2. Login to the [[admin site|The admin site]]. In the Authentication and Authorization panel, click the "Users" link.

3. Type the username of the user you want to promote in the search bar and click "Search".

4. Click on their username in the results.

5. Scroll down until you see a panel titled "Permissions". Check the "Staff status" and "Superuser status" checkboxes. You must check both boxes.

  [[images/user_permissions.png]]

6. Scroll down to the bottom of the page and click "Save".

Now the user is an admin! They will be able to login to the admin site, create organizations, .etc.

If you want to "demote" a user (remove their admin privledges), follow the procedure above, but in step 5, **uncheck** both the staff and superuser checkboxes.

