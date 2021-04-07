# **INSTALLATION**

There are multiple dependencies that are required to utilize the current WhatsApp_scrape projects software.

**Required Hardware**
1) A Laptop or Desktop Computer with either MacOS or Ubuntu
2) SmartPhone

**Required 3rd Party Software**
1) Google Chrome Browser installed on a Laptop or Desktop
2) An Active WhatsApp Account
3) WhatsApp Application installed on a smartphone
4) Python3

## Step 1 Python3
_On Desktop Computer_
1. Check to see if Python3 is installed on the computer
     * Open Terminal and type 

         `python3 --version`
 
     * The terminal should respond with 

         `Python 3.8.2` (it is ok if the response is a different version, as long as it starts with 3)

     * If your response was an error then follow the link below to download python3
       
         [Download python3](https://www.python.org/downloads/)

## Step 2 Google Chrome Account
_On Desktop Computer_
1. [Install Google Chome](https://www.google.com/chrome/)
     * Google Chrome Browser is needed so that the Whats_App software can use Selenium to navigate the users WhatsApp web account.
2. [Create a Google Account](https://accounts.google.com/signup/v2/webcreateaccount?flowName=GlifWebSignIn&flowEntry=SignUp)
     * A Google account is needed so that initial sign in to the WhatsApp web will remember a user's sign-in credentials
3. Sign in to the Google Chrome account 
![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.23.30%20AM.png)

## Step 3 Connect Computer to WhatsApp Web
_On SmartPhone_

1. Go to the app store and download WhatsApp

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%209.29.53%20AM.png)

2. Sign in to a existing WhatsApp account or create a new one

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%209.30.07%20AM.png)

3. Select the 3 dot option menu and Select _WhatsApp Web_

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%209.30.44%20AM.png)

4. Select _LINK A DEVICE_

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%209.31.03%20AM.png)

5. You will now be prompted to Scan a QR code on your Desktop Computer or Laptop with your SmartPhone

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%209.31.38%20AM.png)

6. _On Desktop Computer_ Open Google Chrome Browser, ensure that you are signed into your Google Account, and go to url 
[web.whatsapp.com](web.whatsapp.com)

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.25.21%20AM.png)

7.  Using your SmartPhone scan the QR code and sign into WhatsApp Web
     * Note: you only have to do this once since credentials will be saved into your Google Account

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.26.01%20AM.png)

8. Close Goolge Chrome Browser
     * Ensure **ALL** Google Chrome Browsers are closed on your Desktop Computer or Laptop

## Step 4 Install WhatsApp_Scrape Application
_On Desktop Computer_

1. [Download the GitHub Repo](https://github.com/derekjustin/WhatsApp_scrape)
   * Select "Code" then "Download ZIP"

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.54.25%20AM.png)

   * Save the file to your Desktop (It is ok to save it somewhere else)

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.55.27%20AM.png)

   * Unzip the Folder by double-clicking 

![Before](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.55.51%20AM.png)
![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%208.56.05%20AM.png)

2. Open Terminal 
   * Go to the WhatsApp_scrape-main folder by typing the command 

     `cd ~/Desktop/WhatsApp_scrape-main`

   * Execute initial install shell script (This will create a python virtual environment to run the application)

     `sh install.sh`

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%2010.02.50%20AM.png)


   * Ensure the Google Chrome Browser is closed!
   * Copy and paste `source activate;sh run.sh` into the terminal
       * This will enter the python virtual environment, install needed dependencies, and open the CLI prompt for the application 

![](https://github.com/derekjustin/WhatsApp_scrape/blob/main/wiki/Screen%20Shot%202021-04-07%20at%2010.14.49%20AM.png)

You are now ready to use the WhatsApp_scape application!
Enter one of the CLI commands below to run the application

`scrape_tools`

`group_tools`

`whats_scrape_GUI`

`deactivate`





