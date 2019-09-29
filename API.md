# API

We use NFC to communicate with a simple API. A mariadb server
runs on the DOMOTICS VM to store users. There are the database 
named \"flask\_api\" that contains two tables: 
- user: contains the different registered users as well as the UID of their card  
- history: which contains the history of all the cards scanned  

The available routes to interact with the DB are:

add\_user
=========

-   Description: Adds an user in the user table
-   Method: POST
-   Variables:
    * username: Name of the user
    * uid: Unique ID of the user's card

Example :

    curl -X POST 192.168.15.138:5000/add_user -d "usernmame=DOMOTICS&uid=0123456789"

remove\_user
============

-   Description: Removes an user from the user table
-   Method: POST
-   Variables:
    * username: Name of the user

Example :

    curl -X POST 192.168.15.138:5000/remove_user -d "usernmame=DOMOTICS"

rename\_user
============

-   Description: Rename an user in the user table
-   Method: POST
-   Variables:
    * username: Old name of the user, the one you want to change
    * new\_username: New name of the user

Example :

    curl -X POST 192.168.15.138:5000/rename_user -d "username=DOMOTICS&new_username=Domotics"
