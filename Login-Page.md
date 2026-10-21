# Login 
The login page will be the first page displayed to the user before access is granted to the rest of the website

# The Components
The login page has 3 main components:
- Username
- Password
- Login button

![image](https://media.discordapp.net/attachments/1005644912781434914/1562476376433500300/image.png?ex=6ada2105&is=6ad8cf85&hm=39e6ec1033b2675305b2bd4a214fc2a862143829af4bb01b6fbe2a0ea2525a1f&=&format=webp&quality=lossless)

The username field will allow the user to enter their username and the password field will allow the user to enter their password. The login button will process the given information and check to see if the given credentials are valid.

# Handle Login

Logging in currently will await for the given credentials. If the following credentials do not exist in the database, then an error will be thrown and access will be denied. Otherwise, access will be granted to the next page. 

The login also works on a loading feature. The loading feature will be originally set to false. This is the default state of the button, where the "login" text will display. Upon the click of the login button, it will be set to true where "Logging in.." will be displayed. This will disallow the user to click the button more than one time and also let the user know that their information is currently being processed. 

![image](https://cdn.discordapp.com/attachments/1005644912781434914/1562483968996020315/image.png?ex=6ada2817&is=6ad8d697&hm=10bb2fc101816acc237448fcf18eb083fb75b26d7220c0948b48ef85d5cb9aef&)