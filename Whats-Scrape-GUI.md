# **WHATS SCRAPE GUI**

## **OVERVIEW:**

The group_tools entry point is a Command Line Interface (CLI) that allows the user to run the application within a terminal. If you intend to host the application on a remote server this is the entry point recommended for use. Using the functionality of the group_tools CLI a user can join single/multiple groups in a single command, retrieve a list of all the groups associated with a specified account, and retrieve messages associated with a single/multiple groups. 

***

## **FUNCTIONS:**

* **_join_group:_** (Use to join a single group with WhatsApp URL invite link.)

  The join_group function will first ask the user for a valid WhatsApp URL invite link to be entered into the command line. Once the user enters the link the function will then open the Chrome Browser and navigate to the provided URL. The join_group function will then navigate the WhatsApp Web browser confirmation screens and return a success/failure message to the command line.

* **_join_multiple_groups:_** (Use to join multiple WhatsApp groups by providing a file containing a single group link per line.)

  The join_multiple_groups function will first prompt the user to provide the name of a file within the _'scrape/group_files/groups_to_join'_ directory. The provided file must contain WhatsApp URL group invite links formatted with a single link per line. The function will then read in the file and navigate the WhatsApp Web prompts to join a group. Each link within the provided file will be attempted and any failed links will be written into a file residing in the _'scrape/group_files/groups_failed'_ directory. The created file containing failed groups will have the same name as the original provided file. To retry any failed group links the user can simply rename and copy the failed link file to the _'scrape/group_files/groups_to_join'_ directory and re-run the join_multiple_groups function providing the renamed file. 

* **_single_group_data:_** (Use to retrieve and process raw html data for a single WhatsApp group.)

  The single_group_data function will first prompt the user to provide the name of a WhatsApp group their account has already joined. When providing a group name, please make sure that all special characters/emojis have been accounted for and the provided group name matches the WhatsApp group name exactly. Once a valid group name has been provided by the user the single_group_data function will then automatically navigate the Chrome browser to the users WhatsApp Web account and click on the provided group element. The single_group_data function will then retrieve the raw_html from the browser and save it to the _'/scrape/group_files/raw_html_files'_ directory; named by the timestamp followed by the group name. The single_group_data function will then check if the groups raw html was saved successfully and remove any old raw html files associated with the group name. Finally the single_group_data function will then parse the new raw html file for message data and save it in a pandas pickle file within the _'/scrape/group_files/processed_html_pickles'_ directory.

* **_all_groups_data:_** (Use to retrieve and process raw html data for all WhatsApp groups a users account is associated with.)

  The all_groups_data function will automatically retrieve a list of all the groups a users WhatsApp Web account is associated with. The all_groups_data function will then automatically navigate the Chrome browser to the users WhatsApp Web account and begin cycling through all the groups a users account is associated with. Each time a new group is clicked the Chrome browser will request the html associated with a group for rendering. The all_groups_data function will retrieve the raw html for each group and save it to the _'/scrape/group_files/raw_html_files'_ directory; named by the timestamp followed by the group name. Once all associated groups have been cycled the all_groups_data function will then check to see if the html for each group was saved successfully and will remove any old raw html files associated with each group. Finally the all_groups_data function will then parse each groups new raw html files for message data and save the parsed data to a pandas pickle file within the _'/scrape/group_files/processed_html_pickles'_ directory.

* **_print_groups:_** (Use to print a list of all the groups a user account is associated with to the console.)

  The print_groups function will navigate the Chrome browser to a users WhatsApp Web account and automatically generate a list of all the groups a users account is associated with. Once the group list is complete the print_groups function will then print all the groups a users account is associated with to the command line.

* **_back:_** Use the back keyword to return to the main WhatsApp_scrape application menu.