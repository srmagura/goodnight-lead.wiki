`gl_site` defines some management commands for use in development and testing. To run one of these commands:

    $ python3 manage.py command_name

where `command_name` is the actual command name, of course.

### insert_test_data
**Warning:** Do not run this command in a production environment.

This command creates organizations, sessions, and users for testing purposes. It was originally written for testing the statistics page. Here's a rundown of what the command does:

1. Delete users created in the last run: delete users with `username='testadmin0'` and `username__startswith='testuser'`. This could cause a loss of data if, for example, a real user had a username that started with testuser.
2. Create organizations, sessions, and users:
  * "UNC Chess Club"; session "Fall 2016" (10 users)
  * "Strawhats"; session "East Blue" (9 users); session "Grand Line" (11 users)
  * "Incompletionists"; session "Fall 2019" (10 users)
    * 10 users complete BigFive
    * 9 users complete CoreSelf
    * 2 users complete CareerCommitment
    * 1 user completes Ambiguity and Via
    * 0 users complete FIRO-B or Via
3. For each user, create randomly-generated submissions to each inventory. 

