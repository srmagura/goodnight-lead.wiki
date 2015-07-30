Most administrative actions are performed using the Django admin site. To access the admin site, type the URL `[base_url]/admin` (e.g. `leadlab.com/admin`) into your browser's address bar. If you typed it correctly, the page will display a login form with the title "Django administration". If you have an admin account, entering your login credentials and submitting the form will bring you to the admin site. Regular users do not have access to the admin site. 

The admin homepage looks like this:
[[images/admin_homepage.png]]

Here are descriptions for each of the categories and links on the admin homepage.
* Authentication and Authorization - settings for Django's built-in authentication and permissions systems
  * Groups - a feature we don't currently use
  * Users - view and search through registered users. This page allows you to modify existing users, for example if you want to promote a regular user to an admin

* Gl_Site - settings for LEAD Lab. The "Gl" comes from goodnight-lead, the original name of the LEAD Lab project.
  * Dashboard text - for editing the text that appears on the Dashboard. See [[Editing the Dashboard text]].
  * Organizations - go here to create organizations and sessions. See [[Organizations]].

### Warning about deleting objects
In some places, the admin site gives you the option to delete an object (like an organization or user). Note that when you delete an object, you also delete all other objects that were associated with it. So if 100 users belong to Organization X, deleting Organization X will delete all 100 of those users.