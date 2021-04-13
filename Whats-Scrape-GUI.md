# **WHATS SCRAPE GUI**

## **OVERVIEW:**

The whats_scrape_GUI entry point is a graphic user interface (GUI) that allows the user to run the application using screens and the mouse. If you are running the application on a screen-less server please use the Group Tools CLI instead. If you are running the application on your desktop machine with a screen you can use either the GUI or the CLI. Using the functionality of the whats_scrape_GUI a user can join single/multiple groups through navigating the GUI and providing information when prompted, retrieve a list of all the groups associated with a specified account, and retrieve messages associated with a single/multiple groups. 

***

## **BUTTONS:**

* **_Join Group:_** (Use to join a single group with WhatsApp URL invite link.)

  The "Join Group" button will first ask the user for a valid WhatsApp URL invite link to be entered into the text box. Once the user enters the link the "Join Group" function will then open the Chrome Browser and navigate to the provided URL. The "Join Group" function will then navigate the WhatsApp Web browser confirmation screens and return a success/failure message in a pop-up screen.

![join_group_1](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_group_1.png)

![join_group_2](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_group_2.png)

![join_group_3](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_group_3.png)

***

* **_Join Multiple Groups:_** (Use to join multiple WhatsApp groups by providing a file containing a single group link per line.)

  The "Join Multiple Groups" button will first prompt the user to provide the name of a file within the _'scrape/group_files/groups_to_join'_ directory. The provided file must contain WhatsApp URL group invite links formatted with a single link per line (SEE SAMPLE FILE BELOW). The function will then read in the file and navigate the WhatsApp Web prompts to join a group. Each link within the provided file will be attempted and any failed links will be written into a file residing in the _'scrape/group_files/groups_failed'_ directory. The created file containing failed groups will have the same name as the original provided file. The "Join Multiple Groups" function will also print any failed groups to a success/fail window. To retry any failed group links the user can simply rename and copy the failed link file to the _'scrape/group_files/groups_to_join'_ directory and re-run the "Join Multiple Groups" function providing the renamed file when prompted.

![join_multi_group_1](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_multi_group_1.png)

![join_multi_group_2](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_multi_group_2.png)

![join_multi_group_3](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_multi_group_3.png)

![join_multi_group_4](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_join_multi_group_4.png)

***

* **_Save All Groups Data:_** (Use to retrieve and process raw html data for all WhatsApp groups a users account is associated with.)

  **(THIS ENTIRE PROCESS IS AUTOMATED PLEASE WAIT FOR COMPLETION SCREEN BEFORE STARTING ANOTHER PROCESS)** The "Save All Groups Data" button will automatically retrieve a list of all the groups a users WhatsApp Web account is associated with. The "Save All Groups Data" function will then automatically navigate the Chrome browser to the users WhatsApp Web account and begin cycling through all the groups a users account is associated with. Each time a new group is cycled the Chrome browser will request the html associated with the group for rendering. The "Save All Groups Data" function will retrieve the raw html for each group and save it to the _'/scrape/group_files/raw_html_files'_ directory; named by the timestamp followed by the group name. Once all associated groups have been cycled the "Save All Groups Data" function will then check to see if the html for each group was saved successfully and will remove any old raw html files associated with each group. Finally the "Save All Groups Data" function will then parse each groups new raw html files for message data and save the parsed data to a pandas pickle file within the _'/scrape/group_files/processed_html_pickles'_ directory.

![all_groups_data_1](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_all_groups_data_1.png)

![all_groups_data_2](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_all_groups_data_2.png)

![all_groups_data_3](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_all_groups_data_3.png)

***

* **_Save Single Group Data:_** (Use to retrieve and process raw html data for a single WhatsApp group.)

  The "Save Single Group Data" button will first prompt the user to provide the name of a WhatsApp group their account has already joined. When providing a group name, please make sure that all special characters/emojis have been accounted for and the provided group name matches the WhatsApp group name exactly. Once a valid group name has been provided the "Save Single Group Data" function will then automatically navigate the Chrome browser to the users WhatsApp Web account and click on the provided group element. The "Save Single Group Data" function will then retrieve the raw_html from the browser and save it to the _'/scrape/group_files/raw_html_files'_ directory; named by the timestamp followed by the group name. The "Save Single Group Data" function will then check if the groups raw html was saved successfully and remove any old raw html files associated with the group name. Finally the "Save Single Group Data" function will then parse the new raw html file for message data and save it in a pandas pickle file within the _'/scrape/group_files/processed_html_pickles'_ directory.

![single_group_data_1](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_single_group_data_1.png)

![single_group_data_2](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_single_group_data_2.png)

![single_group_data_3](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_single_group_data_3.png)

***

* **_Print Groups:_** (Use to print a list of all the groups a user account is associated with to screen.)

  The "Print Groups" button will navigate the Chrome browser to a users WhatsApp Web account and automatically generate a list of all the groups a users account is associated with. Once the group list is complete the "Print Groups" function will then print all the groups a users account is associated with to a pop up screen.

![print_groups_1](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_print_groups_1.png)

![print_groups_2](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/gui_print_groups_2.png)

***

* **_Back:_** Use the Back button to return to the main WhatsApp_scrape application menu.