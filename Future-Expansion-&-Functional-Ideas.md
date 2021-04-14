# **FUTURE EXPANSION & FUNCTIONAL IDEAS**

## **OVERVIEW:**

This page contains ideas to expand the Whats Scrape tool in the future. Ideas about features, tools, and code reform live in this page as a guide to assist new contributors to the project in finding ways to contribute. **PLEASE FOLLOW THE FORMATTING OF THE PAGE WHEN ADDING OR REMOVING TASKS. PLEASE REMEMBER TO UPDATE THIS PAGE WHEN A TASK HAS BEEN IMPLEMENTED.**

***

## **TASKS:**

* **_IMPLEMENT A DATABASE MANAGEMENT SYSTEM WITH INTERFACE:_**

 Choose a database management system that best suites the needs for the project to hold data for long term storage. Whats App message data can be in the form of text, pictures, videos, voice recordings, etc. Because message data can be so variable it is probably best to implement a document style database such as MongoDB. An SQL database would most likely be too rigid and inefficient.

***

* **_EXTRACT MORE DATA FROM RAW HTML USING BEAUTIFUL SOUP:_**

 There is a lot more data that can be extracted from the raw html files. 
  1. A complete list of phone numbers associated with a group.
  2. Profile specific user accounts and link all messages across any group with a specific account.
  3. Get creative and find data that may be useful within the raw html files.

***

* **_BYPASS THE NEED FOR SELENIUM:_**

 Selenium does indeed do what is needed for the application to run. However, it is slow as each request needs to be rendered by the browser and selenium then navigates the browser autonomously. It may be possible to bypass the need for selenium using a series of http requests or other tactic. Eliminating the need for selenium would make the application run much faster and be more robust. 