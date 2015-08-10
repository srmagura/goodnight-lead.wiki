Creating LEAD Lab users in the typical way requires access to the Django admin site. But to access the admin site, we first need to create a superuser:

    $ python3 manage.py createsuperuser

After running this command, you will be prompted for a username, email address, and password. By convention, we use the username root_admin for this initial superuser. Once root_admin has been created, you can [[login to the admin site|The admin site]], [[send out user registration information|User registration]], and [[promote users to admin|Promoting a user to admin]].

### An important limitation
Before proceeding with the deployment, you need to be aware of a key limitation of `manage.py createsuperuser`. First a bit of vocabulary: we use the term *public site* to refer to the `gl_site` web application itself. The Dashboard, inventories, and statsitics all belong to the public site while the Django admin site does not. 

LEAD Lab users are stored in the database as two models, a Django `User` object, which contains nothing specific to LEAD Lab, and a `LeadUserInfo` object, which contains information used by LEAD Lab like field of study and graduation date. Logging in to the public site requires a `LeadUserInfo` object. `createsuperuser` creates a Django `User` object, but it does not create an associated `LeadUserInfo` object. Therefore, root_admin, and any other user created using `manage.py createsuperuser`, **cannot login to the public site.**

For this reason, we strongly recommend that you use `manage.py createsuperuser` exactly once &mdash; to create root_admin. Once root_admin exists, you should follow the [[standard user registration process|User registration]]. We also recommend against using root_admin as a personal account; if you want to have a personal account, you should register normally and then use root_admin to [[promote your personal account to admin|Promoting a user to admin]].