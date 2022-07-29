# Introduction
This is a comprehensive overview of the SRS (System Requirement Specification) document which specifies the current established functional and non-functional requirements of the Japanese Writing Evaluator System. For this system our objective and vision is to create a cross platform ionic app. This app needs to be able to allow users to upload images of symbols/words/sentences to the system and get evaluated on it. This will give the user an idea of how efficient they are in writing Japanese.


# Description
The system should allow the user to log into the system using their own credentials and it should match the user to existing users in the database, if the user is not recognized it should allow them to register their profile. Once a user is logged in it should allow them to upload an image of a symbol/word/sentence that they have written and detect which symbol it is supposed to be, the writing style (Kanji, Katakana or Hiragana), compare strokes and give the user points of improvement on the symbol(s) with a score of how well their symbol(s) matches the actual one. The system should also allow users to log out or either remember their credentials and keep them logged in after they have stopped using the app.

# User characteristics

The user should be someone who is interested in learning Japanese. The user should be able to use a smart device. The user should have access to the internet to either  be able to download the application or use the website. 
* Admin: 
* A person who manages the JWE platform.
* A person who can manage users 
* A person who can manage JWE 
* A person who can help users with functionality and understands what JWE does.


* User 
* A person who wants to learn the different Japanese writing styles
* A person who can upload an image and or take a picture 
* A person who can grant access to their storage and camera 

# User manual 
[UserManual.pdf](https://github.com/COS301-SE-2022/Japanese-Writing-Evaluator/files/9214252/UserManual.pdf)

# Functional requirements

* R1: The user should be able to upload an image of a written symbol.
* R2: Suggestions on symbols the user could attempt

* R3: The system will implement authentication:
  * R3.1: When a user logins a token is generated.
  * R3.2: The user should be able to register and/or log in.
  * R3.3: Allow users to reset their passwords.
  

* R4: The AI will be able to evaluate the image the user uploaded:
  * R4.1: The uploaded symbol should be evaluated by detecting the strokes in the image. 
  * R4.2: The software should then evaluate the relationship between the detected strokes and provide a score based on how well it matches the rules.
  * R4.3: Highlight which strokes and relations do not match precisely by comparing them to that of the database.
  * R4.4: The software should detect a character of an uploaded image without specifying what character it is supposed to be.
  * R4.5: Identifying the writing style based on the uploaded image.
  * R4.6: Able to evaluate if the image uploaded is acceptable in order to assess.
  * R4.7: Must work for the hiragana alphabet. It can be limited to a small set of characters.
  * R4.8: Let it work for katakana.
  * R4.9: Let it work for kanji.

* R5: The system will give the user feedback:
  * R5.1: Show how the strokes can be adjusted to score better.
  * R5.2: The image and score will be stored to track progress.
  * R5.3: Send a weekly email to the user entailing their progress over the week.

* R6: Adapt the homepage to display characters that are specifically requested for practice.

# User Stories

## Forgot Password:
In the event that the user has forgotten their password, they can click the forgot password link where they will be redirected to the forgot password page. Here they will enter their email, if the email is valid we will send them a link to reset the password.  When they click the link they will be directed to the reset password page where they will be able to enter a new password and reenter the new password in the next tab. If the password is strong the reset will be successful.

## Login:
On the login page, the user is given the option to log in with a valid email and password. Once entered they click on login and on successful login they will be redirected to the home page, otherwise if one of the credentials is invalid the incorrect one will then be highlighted and the user will have to enter valid credentials and try again.

## Signup:
The user will click the Signup link and the user will be redirected to the SignUp page, the user will then be prompted to enter valid credentials (username, email password). The user will then click the Signup button. On successful registration, the user will be redirected to the login page. If the user already exists a notification will notify the user and then they will have the ability to click the back button to return to the login page. If the user entered invalid credentials the user will be informed by a display of red text underneath the input box where invalid details were entered.

## Upload image: 
The user will click on the try button and the user will be redirected to the upload page. The user will then click on “Choose image” and select the image that they would like to be tested. The user then clicks the “Evaluate” button. A pop up will then display the user score for that upload.
 
## Check Progress:
When clicking on the progress button it will redirect the user to the progress page where they will view the progress of the characters that they have practised over time. When the user clicks on the progress of a specific character, a popup will appear with more details of the specific character's progress as a line graph, the line graph will show progress per 10 images.
 
## Dropdown Option:
The user will have the option to click a dropdown on the home page, a menu will then be displayed giving the user options to choose which alphabet (Hiragana, Kanji, Katakana) they would like to practise. When they select the option that they desire, the home page will display characters that they could practise within that specific writing style.

# Service Contracts

## 1.1 Login
**Service Contract Name:**
*  Login which takes in the user email and password. 
  
**Pre-conditions:**
* The user must be a registered user.
* A valid email address and password must be provided.
  
**Post-conditions:**
* The user will be signed into the system and navigated to the main/landing page.
  
**Actors:**
* The User is the client of the system.
  
**Scenario:**
* The user is on the login page and wants access to the system they pass in their information. That information is verified by the system and grants or denies access.

## 1.2 SignUp
**Service Contract Name:**
   * SignUp which takes in the user information(name, password and email and then creates a user
  
**Pre-conditions:**
   * The user must not be a registered user.
  
**Post-conditions:**
   * A verified user must be created.
   * The user will be navigated to the signup page.
  
**Actors:**
   * The User is the client of the system.

**Scenario:**
   * The user wants to have access to the system but is not registered/verified they go to the signup page and they can register. 

## 1.3 Upload Image
  Service Contract Name:
   * UploadImage, which is supposed to take in an image and upload it to the storage service

  Pre-conditions:
   * The parameter that is required is an image that must be added to the storage service

  Post-conditions:
   * An image is added to the storage service and in the database, the path to it is associated with the specific user

  Actors:
   * User

  Scenario:
   * The upload image function is called and an image is passed in and stored

## 1.4 Forgotten Password
  Service Contract Name:**
   *  Forget password which takes in the user verified email and the new password.

**Pre-conditions:**
   * The user must be a registered user with a verified email.

**Post-conditions:**
   * The password of the user is changed.
   * The user is navigated to the login page.

**Actors:**
   * User as the client to the system.

**Scenario:
   * When a registered user forgets their password and wants to access the system they click the forgot password and they are sent an email with the link to the forgot password page. They then can change their password and now with their new password they can access the system.

## 1.5 Suggest Characters
  Service Contract Name:
   * SuggestChar which is supposed to display possible images that the user could possibly practise.

  Pre-conditions:
  * Each character is already stored within a database.

  Post-conditions:
  * The user can upload an image of the suggested character

  Actors:
  * Both the user as a client and the system

  Scenario:
  * The user has logged into the app and is on the homepage, the user taps one of the characters suggested in order to practise that 
    character, at that moment she/he is given the ability to upload an image of that character.

## 1.6 Compare Characters
  Service Contract Name:
   * CompareCharacter which takes in a character

  Pre-conditions:
  * The user must be a registered user.
  * The user must have already uploaded an image.
  * The image must have already passed through an isolated character if it is not a single character.

  Post-conditions:
  * The function must return the proficiency score
  * Then pass that into the report score.

  Actors:
  * AI

  Scenario:
  * The user uploads the image and the AI compares the whole character to the saved character to check how accurate the character is.

## 1.7 Get FeedBack

  Service Contract Name:
   * getFeedback, returns the rating of the evaluated image 

  Pre-conditions:
  * Image should be evaluated

  Post-conditions:
  * If an image is evaluated, it gets the feedback for the image that was evaluated.
  * If an image is not evaluated, nothing happens

  Actors:
  * User

  Scenario:
  * The user will upload an image which will then be evaluated and the rating/score of how well the character was written will be received as feedback.

## 1.8 Compare Strokes
  Service Contract Name:
   * CompareStroke, which takes in a stroke

  Pre-conditions:
  * An image should be uploaded that is currently being evaluated.
  * The character from the uploaded image needs to be isolated.

  Post-conditions:
  * A proficiency score will be compiled based on the relationships of the strokes and their accuracy compared to the ones stored in the database.

  Actors:
  * AI

  Scenario:
  * The user uploads an image, and then the character from the image is isolated. Once the character is isolated the AI will compare the strokes of the isolated character with the strokes stored and give a score on the accuracy.
 
## 1.9 Report Score

  Service Contract Name:
   * Reports the score of the image back to the associated image.

  Pre-conditions:
  * Receives a proficiency score and reports that score back to the associated image

  Post-conditions:
  * A rating is returned of the image.

  Actors:
  * System

  Scenario:
  * The report score function is called to compare characters once a character has been compared to the actual one stored in the storage service. Once it is called it returns a rating to the associated image.

## 1.10 Detect Stroke

  Service Contract Name:
  * DetectStroke, detects which stroke it is supposed to be based on the character that has been identified


  Pre-conditions:
  * Receives an isolated character and evaluates the individual strokes 

  Post-conditions:
  * Returns the strokes that the character is made up of

  Actors:
  * AI

  Scenario:
  * A character is passed in and it’s individual strokes are compared to those of the actual character it is associated with in the database

## 1.11 View Average Score 

  Service Contract Name:
  * The average score is calculated and displayed to the user


  Pre-conditions:
  * None 

  Post-conditions:
  * the user views their score

  Actors:
  * Calculate and return average score

  Scenario:
  * The user will be able to see their overall average score on their progress report

## 1.12 Isolate Character

  Service Contract Name:
   * Takes an image with a sentence and isolates the different characters to compare them.

  Pre-conditions:
  * Uploaded image

  Post-conditions:
  * Identified character

  Actors:
  * User's input is isolated for the AI to use 

  Scenario:
  * The user will be able to see their overall average score on their progress report


## 1.13 Identify character:
Service Contract Name:
   * The users input is compared to the character 

  Pre-conditions:
  * Image
  
  Post-conditions:
  * Returns which character is being compared


  Actors:
  * AI

  Scenario:
  * When the user uploads an image it will recognise which character they uploaded


# Class diagram
![WhatsApp Image 2022-05-24 at 3 27 01 PM](https://user-images.githubusercontent.com/73443014/170047541-234de75a-a5dd-45ec-a45d-288659b8218c.jpeg)


### Quality requirements

* Reliability:
> Our system is an education based system therefore our character recognition should have a high accuracy rate of 95% for each character the user uploads. The feedback received from the AI on the character that is being practiced by the user should be accurate..
* Availability:
> For any system availability is important because what is the point of the system if it is not always available.
> We plan to have the system available 95% of the time.
> We hope to also host the system with a third party that has multiple servers so that if one is down the is always back up also.
* Scalability:


> The system has the potential to be used by multiple people at a time so it is important to make sure it is scalable and can be used by multiple clients at a time.
* Usability:
> We plan to have a system that is easy to use for our client with the idea in mind that the users could be people how are not that used to technology and all age groups
> We plan to achieve this by creating a UI that is easy to use and very functional.
* Security:
> In terms of security the system does not have a lot of sensitive information thus integrity is not prioritized, however, we can practice it in the sense of protecting user login information.
> It is However very important to secure the system as a whole. The low coupling of the system adds a layer of security in that corrupting a part of the system will not affect the system as a whole.
> We also plan to use prepared statements to prevent SQL injection.
* Maintainability:
> We plan to have user feedback so that we will try to update the system frequently to make maintaining the system quite easily. And because our system will be loosely coupled, it makes it easier for us to maintain the system by working on one component without affecting the other
* Reusability:
 > How the software will be built: the front-end and the back-end are loosely coupled which means if ever the need arises in the future to change or use some part of the system in another system all the other parts will not be affected.
 > Also the AI is part of the back-end however it is not exactly aware of the backend and neither is the backend so it will be easy to reuse the AI in another system. We want to achieve a reusability rate of around 90% so that components of the system can be reused across other foreign systems.
* Performance:
 > 

# Use Case Diagram
## Change Display Character
![change_display_char](https://user-images.githubusercontent.com/73443014/172984947-3b769fd7-fbd6-4234-a7e0-03bd7b34ad24.png)
## UploadImage
![UploadImage](https://user-images.githubusercontent.com/73443014/172984957-55f59a5c-6ac8-4d20-91ad-5c2a2fd84021.png)


# Trace-ability matrix
<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/SIPHES~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/SIPHES~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\,";
	mso-displayed-thousand-separator:" ";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:Calibri, sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{text-align:center;
	vertical-align:middle;}
.xl64
	{text-align:center;
	vertical-align:middle;
	border:1.0pt solid windowtext;}
.xl65
	{text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl66
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl67
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:1.0pt solid windowtext;}
.xl68
	{text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl69
	{font-size:16.0pt;
	text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:none;
	border-bottom:none;
	border-left:none;
	background:#00B0F0;
	mso-pattern:black none;
	white-space:normal;
	mso-rotate:90;}
.xl70
	{font-size:16.0pt;
	text-align:center;
	vertical-align:middle;
	background:#00B0F0;
	mso-pattern:black none;
	white-space:normal;
	mso-rotate:90;}
.xl71
	{text-align:center;
	vertical-align:middle;
	border-top:1.0pt solid windowtext;
	border-right:1.0pt solid windowtext;
	border-bottom:1.0pt solid windowtext;
	border-left:none;}
.xl72
	{font-size:16.0pt;
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:none;
	border-bottom:none;
	border-left:1.0pt solid windowtext;
	background:#00B0F0;
	mso-pattern:black none;}
.xl73
	{font-size:16.0pt;
	text-align:center;
	vertical-align:middle;
	background:#00B0F0;
	mso-pattern:black none;}
.xl74
	{mso-number-format:"\0022R\0022\#\,\#\#0\;\[Red\]\\-\0022R\0022\#\,\#\#0";
	text-align:center;
	vertical-align:middle;
	border-top:none;
	border-right:1.0pt solid windowtext;
	border-bottom:none;
	border-left:1.0pt solid windowtext;}
.xl75
	{mso-number-format:"\0022R\0022\#\,\#\#0\;\[Red\]\\-\0022R\0022\#\,\#\#0";
	text-align:center;
	vertical-align:middle;
	border:1.0pt solid windowtext;}
-->
</style>
</head>

<body link="#0563C1" vlink="#954F72">



Use Cases
--
functional Requrements |   | 1,1 | 1,2 | 1,3 | 1,4 | 1,5 | 1,6 | 1,7 | 1,8 | 1,9 | 1,1 | 1,11 | 1,12 | 1,13
R1 |   |   | X |   |   |   |   |   |   |   |   |   |  
R2 |   |   |   |   | X |   |   |   |   |   |   |   |  
R3.1 | X |   |   |   |   |   |   |   |   |   |   |   |  
R3.2 | X | X |   |   |   |   |   |   |   |   |   |   |  
R3.3 |   |   |   | X |   |   |   |   |   |   |   |   |  
R4.1 |   |   |   |   |   | X |   | X |   | X |   |   |  
R4.2 |   |   |   |   |   | X |   | X |   | X |   | X |  
R4.3 |   |   |   |   |   |   |   | X | X | X |   | X |  
R4.4 |   |   |   |   |   |   |   | X | X | X |   |   |  
R4.5 |   |   |   |   |   | X |   |   |   |   |   |   |  
R4.6 |   |   |   |   |   |   |   |   |   |   |   |   |  
R4.7 |   |   | X |   |   |   |   |   |   |   |   |   |  
R4.8 |   |   |   |   |   | X |   |   | X |   |   |   | X
R4.9 |   |   |   |   |   | X |   |   | X |   |   |   | X
R5.1 |   |   |   |   |   |   | X |   | X |   |   |   | X
R5.2 |   |   |   |   |   |   | X |   | X |   | X |   | X
R5.3 |   |   | X |   |   |   | X |   |   |   |   |   |  
  |   |   |   |   |   |   |   |   |   |   |   |   |  



</body>

</html>

