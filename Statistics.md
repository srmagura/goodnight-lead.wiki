LEAD Lab has a statistics page that allows you to view plots and statistics for collected inventory data. To get to the stastics page, first login to LEAD Lab. Then click the "Statistics" link in the navigation bar at the top of the page. If you are using your phone, you'll need to tap the [[images/navbar_button.png]] icon to show the navigation bar.

### What is a metric?
To fully understand the statistics page and export files, you need to understand what a *metric* is. An inventory is a questionnaire &mdash; users choose an answer for each question and then click "submit". LEAD Lab then uses the a user's answers to compute metrics. Each metric provides a meaningful piece of information about the user's inventory submission.

It's easiest to understand metrics by looking at some examples. The Big Five inventory defines five metric types: extraversion, agreeableness, conscientiousness, emotional stability, and openness. Each metric is a number in the range 1, ..., 7. For example, 

    extraversion = (answer1 + (8 - answer6)) / 2,

where `answer1` is the user's response to question 1, written as a number from 1 to 7. The other four metric types for Big Five are defined by similar formulae. Whenever a user completes the Big Five inventory, LEAD Lab calculates these five metrics and stores each of them in the database. While there are only 5 metric types for Big Five, there will be many more metric objects in the database if multiple users have filled out the inventory.

Different inventories have different metric types. For example, Tolerance of Ambiguity has a single metric (score), while VIA has one metric for each strength (so 24 in total).

### Export files
Export files contain a list of all users in the current sample. In the Excel spreadsheet format, each user gets its own row. The columns are used to store different information about that user: their organization, their session, and each of their metric objects. If you're unsure of what information export files contain, we recommend downloading one and investigating it for yourself.

Non-technical users will want to stick with the Excel spreadsheet format. Even if you don't use Microsoft Office, you can open the spreadsheet in another office suite, like LibreOffice or Google Sheets. Programmers may find the [[JSON|https://en.wikipedia.org/wiki/JSON]] format to be more convenient.