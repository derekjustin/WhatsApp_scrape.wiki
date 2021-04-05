# **GROUP TOOLS CLI**

## **OVERVIEW:**

The group_tools entry point is a Command Line Interface (CLI) that allows the user to run the application within a terminal. If you intend to host the application on a remote server this is the entry point recommended for use. Using the functionality of the group_tools CLI a user can join single/multiple groups in a single command, retrieve a list of all the groups associated with a specified account, and retrieve messages associated with a single/multiple groups. 

***

## **FUNCTIONS:**

* join_group: (Used to join a single group with WhatsApp URL invite link.)

> The join_group function will first ask the user for a valid WhatsApp URL invite link to be entered into the command line. Once the user enters the link the function will then open the Chrome Browser and navigate to the provided URL. The join_group function will then navigate the WhatsApp Web browser confirmation screens and return a success/failure message to the command line. 
