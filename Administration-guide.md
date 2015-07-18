LEAD Lab is designed so that non-technical administrators can perform most administrative actions.

## The Base URL
When you view an organization for the first time in the admin site, there will be a message that reads: "First time setup: *click here* to set \[base_url\]." Before setting the base URL, registration URL's will look like `[base_url]/secret-code` where `secret-code` is a 32 character string like `f3e33e3e29d211e5bfcbac7289efe19c`. Before you send a registration link to users, you need to configure the site so that your actual base URL, e.g. `https://www.leadlab.com`, is included in the URL. 

Clicking the link in the message at the top of the organization view will open a new browser tab to the page `/set_base_url`. The success message "Base URL saved in the database: ..." should be displayed. If you refresh the organization view, the message asking you to set the base URL will no longer be there. Registration URL's will now include your actual base URL automatically. 

If you base URL changes, perhaps if you changed domain names, you will need to revisit the `/set_base_url` page to update the database. To get to this page, you will need to type the URL in your browser's address bar. For example, if your domain is `leadlab.com`, then type `leadlab.com/set_base_url` in the address bar. The page will display a message confirming that the new base URL was saved.