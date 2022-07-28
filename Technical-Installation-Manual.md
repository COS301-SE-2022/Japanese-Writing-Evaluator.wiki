# Introduction

This document serves as a technical installation manual detailing all the prerequisites, installation guidelines and deployment of the Japanese Writing Evaluator web application to get it working on your operating system. The system works on an upload and evaluation basis in which the user uploads an image of a Japanese (Hiragana, Katakana or Kanji) character which is then evaluated by the system to determine how well it matches what the actual character is, but before this can be done all the steps herein contained need to be completed. The user will be required to have pre installed the same or more recent version of Python 3, Angular version 13, Ionic version 6 and Node version 16, with OS based instructions in the prerequisites section for users who have not yet installed the technologies. Thereafter the Installation and Running sections need to be followed and once that is done the user will then be allowed to access and enjoy the system.

# Prerequisites

### Needed for backend:

* Python version 3

**Installation for Windows:**
1. Navigate to https://www.python.org/downloads/windows/ on your preferred browser.
2. Search for any version 3 of Python.
3. Click the Windows x86-64 executable installer or Windows x86 executable installer link to download.
4. Open the executable to run it.
6. Note - You may customize the settings of Python according to your preferences, before installation,  by clicking the Customize Installation link before step 8. 
6. Click install now.

**Installation for Mac:**
1. Navigate to https://www.python.org/downloads/macos/ on your preferred browser.
2. Click the Latest Python 3 Release link  to download.
3. Open the executable to run it.
4. Press Continue a few times until you’re asked to agree to the software license agreement. Then click “Agree”.
5. Determine where you would like to software to be located
6. Click install now.

**Installation for Linux:**
1. Open the terminal.
2. Run the following commands:
   * sudo apt-get update
   * sudo apt-get install python3

### Needed for frontend:

* Angular version 13 (install Node first)

**Installation:**
1. Open the terminal.
2. Run the following command:
   * npm install -g @angular/cli 

* Ionic version 6  (install Node first)

**Installation:**
1. Open the terminal.
2. Run the following command:
   * npm install -g @ionic/cli 

* Node version 16

**Installation for Windows:**
1. Navigate to https://nodejs.org/en/download/ on your preferred browser.
2. Click on the “Window Installer” to download.
3. Open the executable to run it.
4. Click the “Next” button until you have the option to install.
5. Click “Install”.

**Installation for Mac:**
1. Open the terminal
2. Run the following commands:
   * brew update
   * brew install node

**Install for Linux:**
Open the terminal
Run the following commands:
sudo apt install nodejs

* Yarn version 1.22.18 or higher

**Installation for Windows:**
1. Open terminal.
2. Run the command:
   * npm install --global yarn
   * yarn --version (to check the version)

**Installation for MacOS:**
1. Open terminal.
2. Run the command:
   * brew install yarn
   * yarn --version (to check the version)
   * brew install

**Installation for Linux:**
1. Open terminal.
2. Run the command:
   * sudo apt install --no-install-recommends yarn
   * yarn --version (to check the version)


# Installation
To install our system you will have to clone our system you can do this in one of two ways
1. You can use your terminal or git bash using the git clone command:
* First go to our repository on github and copy our repository url



* Then open the terminal or git bash on the folder you want to save the project and run the git command.


2. Or rather you can use the gitHub desktop:
* First go to our repository on github and copy our repository url as above.
* Then open gitHub desktop and on the top navbar click file then clone repository( or press Ctrl+Shift+o)



* Then go to the url tab and past the url. You can also choose the folder you prefer cloning to.



* Visit https://desktop.github.com/ to install gitHub desktop
Please make sure all your system has met all the prerequisites before installing the system for it to work.

# Deployment/Running

After you have completed all installation steps, you can do the following:

1. Open the folder that has the cloned git repository
2. Open your preferred IDE or the terminal

  * Run the following prerequisites for backend:
    * Start by running the command cd backend, to navigate to the backend folder   
    ![backendc](https://user-images.githubusercontent.com/49733146/181655069-fdc97066-5709-46ad-af8b-3dfe9e1f410a.png)


    * Once you are in the backend folder, run the command pip install -r requirements.txt   
    ![pip](https://user-images.githubusercontent.com/49733146/181655222-b8cc4a72-0ace-47e8-9734-9d2ed23d879f.png)


  * Run the following prerequisites for frontend:
    * Start by installing the node packages by running yarn install   
    ![yarn](https://user-images.githubusercontent.com/49733146/181655302-6d03480b-1845-490c-95ff-cc9202d25a34.png)



### Development mode
* If you prefer using your terminal
  * To run backend do the following:
    * run the following command yarn api   
    ![api](https://user-images.githubusercontent.com/49733146/181656128-1abf25ce-8a8d-4006-91e3-46c588641726.png)


   * To run frontend do the following:
     * Run the command yarn start   
     ![star](https://user-images.githubusercontent.com/49733146/181655899-dadc2265-cbad-450e-b195-64933b280670.png)


### Production mode: 

* **Frontend:**
  * **Android:**
    * ionic cordova run android --device 
    * This will produce a debug build of your app, both in terms of Android and Ionic’s code

* **IOS:**
    * ionic cordova build ios --prod 
    * Open the “.xcodeproj” file in “platforms/ios/” in Xcode
    * Connect your phone via USB and select it as the run target
    * Click the play button in Xcode to try to run your app

* **Backend:**
  * **Run the commands:**
     * pip install waitress
     * waitress-serve --call 'flaskr:create_app'

