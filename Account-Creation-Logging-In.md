# Landing Page 
The landing page will be the first page displayed to the user before access is granted to the rest of the website

<img width="796" height="626" alt="image" src="https://github.com/user-attachments/assets/5254f2b3-c543-4155-aaf3-658ddbad13ca" />

## Login & Signup
The login page has 3 main components:
- Username(Email)
- Password
- Login button

<img width="475" height="501" alt="image" src="https://github.com/user-attachments/assets/fec0cf0e-881e-411c-ae04-30df35c43505" />

The username field will allow the user to enter their username and the password field will allow the user to enter their password. The login button will process the given information and check to see if the given credentials are valid. 

The sign up page has 3 main components:
- Email
- Password
- Sign Up button

<img width="572" height="557" alt="image" src="https://github.com/user-attachments/assets/076f9756-a58f-4239-9058-4d5d5fd804af" />

The Sign Up button will create an account based on the currently input username and password. 

## Handle Login

Logging in currently will await for the given credentials. If the following credentials do not exist in the database, then an error will be thrown and access will be denied. Otherwise, access will be granted to the next page. 

The login also works on a loading feature. The loading feature will be originally set to false. This is the default state of the button, where the "login" text will display. Upon the click of the login button, it will be set to true where "Logging in.." will be displayed. This will disallow the user to click the button more than one time and also let the user know that their information is currently being processed. 

# Reset Password
The reset password page prompts the user to input their email and send themselves a code such that they can reset their password. 

<img width="563" height="425" alt="image" src="https://github.com/user-attachments/assets/e03f86a0-67bc-434a-bb72-d83ebeb78a06" />


