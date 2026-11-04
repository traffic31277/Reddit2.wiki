# Login (Landing) Page 
The login page will be the first page displayed to the user before access is granted to the rest of the website

## The Components
The login page has 3 main components:
- Username(Email)
- Password
- Login button
- Create Account button
- Sign Up button
- Reset Password Button

<img width="1459" height="853" alt="image" src="https://github.com/user-attachments/assets/058a824d-5f48-46d4-bc44-a0e9ee7d9860" />

The username field will allow the user to enter their username and the password field will allow the user to enter their password. The login button will process the given information and check to see if the given credentials are valid. The Sign Up button will create an account based on the currently input username and password. Reset Password similarly brings the user to a page that allows them to complete that action.

## Handle Login

Logging in currently will await for the given credentials. If the following credentials do not exist in the database, then an error will be thrown and access will be denied. Otherwise, access will be granted to the next page. 

The login also works on a loading feature. The loading feature will be originally set to false. This is the default state of the button, where the "login" text will display. Upon the click of the login button, it will be set to true where "Logging in.." will be displayed. This will disallow the user to click the button more than one time and also let the user know that their information is currently being processed. 

# Reset Password
The reset password page prompts the user to input their email and send themselves a code such that they can reset their password.

<img width="1459" height="426" alt="image" src="https://github.com/user-attachments/assets/54fc2cdd-b3db-438c-95a6-3ab0c7f6aff7" />


