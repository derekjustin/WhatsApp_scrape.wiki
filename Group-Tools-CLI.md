# **GROUP TOOLS CLI**

## **OVERVIEW:**

The group_tools entry point is a Command Line Interface (CLI) that allows the user to run the application within a terminal. If you intend to host the application on a remote server this is the entry point recommended for use. Using the functionality of the group_tools CLI a user can join single/multiple groups in a single command, retrieve a list of all the groups associated with a specified account, and retrieve messages associated with a single/multiple groups. 

***

## **FUNCTIONS:**

* **_join_group:_** (Used to join a single group with WhatsApp URL invite link.)

  The join_group function will first ask the user for a valid WhatsApp URL invite link to be entered into the command line. Once the user enters the link the function will then open the Chrome Browser and navigate to the provided URL. The join_group function will then navigate the WhatsApp Web browser confirmation screens and return a success/failure message to the command line.

* **_join_multiple_groups:_** (Used to join multiple WhatsApp groups by providing a file containing a single group link per line.)

  The join_multiple_groups function will first prompt the user to provide the name of a file within the **'scrape/group_files/groups_to_join'** directory. The provided file must contain WhatsApp URL group invite links formatted with a single link per line. The function will then read in the file and navigate the WhatsApp Web prompts to join a group. Each link within the provided file will be attempted and any failed links will be written into a file residing in the **'scrape/group_files/groups_failed'** directory. The created file containing failed groups will have the same name as the original provided file. To retry any failed group links the user can simply rename and copy the failed link file to the **'scrape/group_files/groups_to_join'** directory and re-run the join_multiple_groups function providing the renamed file. 