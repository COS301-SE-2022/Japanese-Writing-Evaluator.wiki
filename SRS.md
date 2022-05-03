# Introduction
This is a comprehensive overview of the SRS (System Requirement Specification) document which specifies the current established functional and non-functional requirements of the Japanese Writing Evaluator System. For this system our objective and vision is to create a cross platform ionic app. This app needs to be able to allow users to upload images of symbols/words/sentences to the system and get evaluated on it. This will give the user an idea of how efficient they are in writing Japanese.


# Description
The system should allow the user to log into the system using their own credentials and it should match the user to existing users in the database, if the user is not recognized it should allow them to register their profile. Once a user is logged in it should allow them to upload an image of a symbol/word/sentence that they have written and detect which symbol it is supposed to be, the writing style (Kanji, Katakana or Hiragana), compare strokes and give the user points of improvement on the symbol(s) with a score of how well their symbol(s) matches the actual one. The system should also allow users to log out or either remember their credentials and keep them logged in after they have stopped using the app.

# User characteristics

The intended users of JWE will be learners of the Japanese language.Foreigners who can understand, read and legibly write in Japanese have a competitive business advantage over others. Our users will be foreigners looking to learn to have the competitive edge in the workforce. Their educational level should be that the user can write Japanese at a basic level. The technical skills of the user should consist of uploading pictures onto the system.The age range should be from 6+ years of age. No, IT expertise or experience is required. 

# Functional requirements
* The user should be able to upload an image of a written symbol.
* The uploaded symbol should be evaluated by detecting the strokes in the image. 
* Various strokes must be matched against their counterparts in the image.
* The software should then evaluate the relationship between the detected strokes and provide a score based on how well it matches the rules.
* Highlight which strokes and relations do not match precisely.
* Must work for the hiragana alphabet. It can be limited to a small set of characters.

* Show how the strokes can be adjusted to score better.
* Allow uploading images of entire words and sentences. Evaluate the quality of each character individually and how each character looks compared to one another.
* The software should detect a character of an uploaded image without specifying what character it is supposed to be.
* Let it work for katakana and a few kanji.

* Suggestions on symbols the user could attempt
* Identifying the writing style based on the uploaded image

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
    * The User as the client of the system.
  
**Scenario:**
    * The user is on the login page and wants access to the system they pass in their information. That information is verified by the system and grants or denies access.

## 1.2 SignUp
**Service Contract Name:**
   * SingUp which takes in the user information(name, password and email) then creates a user
  
**Pre-conditions:**
   * The user must not be a registered user.
  
**Post-conditions:**
   * A verified user must be created.
   * The user will be navigated to the sign page.
  
**Actors:**
   * The User as the client of the system.

**Scenario:**
   * The user wants to have access to the system but is not registered/verified they go to the signup page and they can register. 

## 1.3 Upload Image
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.4 Forgotten Password
**Service Contract Name:**
   *  Forget password which takes in the user verified email  and the new password.

**Pre-conditions:**
   * The user must be a registered user with a verified email.

**Post-conditions:**
   * The password of the user is changed.
   * The user is navigated to the login page.

**Actors:**
   * User as the client to the system.

**Scenario:**
   * When a registered user forgets their password and wants to access the system they click the forgot password and they are sent an email with the link to the forgot password page. They then can change their password and now with their new password they can access the system.

## 1.5 Suggest Characters
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.6 Get Feedback
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.7 Send Image
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.8 View Average Score
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.9 Isolate Character
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.10 Identify Character
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.11 Detect Stroke
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.12 Compare Stroke
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

## 1.13 Compare Character
**Service Contract Name:**
   * CompareCharacter which takes in a character.

**Pre-conditions:**
   *  The user must be a registered user.
   * The user must have already uploaded an image.
   * The image must have already passed through an isolated character,if it is not a single character.

**Post-conditions:**
   * The function must return the proficiency score.
   * Then pass that into reportScore.

**Actors:**
   * AI

**Scenario:**
   *  The user uploads the image and the AI compares the whole character to the saved character to check how accurate the character is.

## 1.14 Report Score
  Service Contract Name:
   
  Pre-conditions:

  Post-conditions:

  Actors:

  Scenario:

# Class diagram
![JWE domain model (4)](https://user-images.githubusercontent.com/49733146/166442707-335cfab9-4098-47db-b64d-523367955551.jpg)

### Quality requirements

* Reliability:
> In terms of reliability the user obviously expects the system to be reliable when giving feedback, thus the AI we create will have a high accuracy rate.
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
> In terms of security the system does not have a lot of sensitive information thus integrity is not prioritised, however we can practise it in the sense of protecting user login information.
> It is However very important to secure the system as a whole. The low coupling of the system adds a layer of security in that corrupting a part of the system will not affect the system as the whole.
> We also plan to use prepared statements to prevent SQL injection.
* MAINTAINABILITY:
> We plan to have user feedback so that we will try to update the system frequently to make maintaining the system quite easy.
* Reusability:
 > How the software will be built: the front-end and the beck-end are loosely coupled which means if ever the need arises in the future to change or use some part of the system in another system all the other parts will not be affected.
 > Also the AI is part of the back-end however it is not exactly aware of the backend and neither is the backend so it will be easy to reuse the AI in another system.

# Trace-ability matrix
