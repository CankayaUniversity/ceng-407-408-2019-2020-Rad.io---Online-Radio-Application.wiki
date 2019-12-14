# Software Design Description

## Table of Contents
* [Introduction](#introduction)
  * [Vision Statement](#vision-statement)
  * [Design Goals](#design-goals)
  * [Definitions, acronyms, and abbreviations](#definitions)
  * [Overview](#overview)
* [User Interface](#user-interface)
* [Proposed software architecture](#proposed-software-architecture)
* [Subsystem services](#subsystem-services)
* [Glossary](#glossary)

## Introduction

This document provides detailed information about the requirements of the radio system softwares. It will include the vision statement and domain analysis regarding the project. As well as designs and detailed description of the system for both mobile and web platforms.

### Vision Statement

We aimed to develop a fast, interactive, and user-friendly online radio application that works on both web and mobile platforms. Our platform will use modern solutions and functionalities such as analyzing the audience and improving our user experience based on it. Minimalist and responsive design to improve usability. Scalable server infrastructure to handle the incoming traffic using modern solutions.

### Design Goals 

The project is designed to be convenient, secured, helpful, and provides functionalities.

Convenient: UI of the project will be as simple as possible. Users will use this application easily to find their intended web resource as well as it minimizes the amount of tabs and pages of the user.

Security: application will have captcha system which is useful to prevent against login brute-force attacks with that even if the user has a simple password we are preventing attacker to find that out easily.

Helpful: the application will be provided a helping service through email for users who have a report or a complain about an action and are free to ask and send an email whenever they want.  

Functionality: application will include everything needed for the radio application. Users 
have their freedom to become a member of the application as they get new features provided by the system. The application will include live radio streaming service, live chat, joining surveys, listening to missed live streams (podcasts) and listening to music through Spotify integration. 

### Definitions, acronyms, and abbreviations

Convenient: easy to use.

Brute-force attack: a brute-force attack consists of an attacker submitting many passwords or passphrases with the hope of eventually guessing correctly.

UI: User Interface.

Tab: Marker used to select additional web page(s) that have been opened in the browser window.

### Overview

The Rad.io system provides people a basic and functional online radio broadcasting station with a convenient UI and new things to learn and fun timings with others.

## User Interface

### Overview of User Interface

In this section of the document, layout of the pages are presented in below figures. From now on unregistered users will be referred as **U-user**, registered user will be referred as **R-user**, users which registered with Spotify will be referred as **S-user** and ‘**users**’ word will be used for all type of users.

**Opening Page**

![Opening](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Opening_Page.jpeg)
* The opening page has the information about the group.


**Live Stream Page**

![Live Stream](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Live_Stream.jpeg)

* The Live Stream Page is the interface that the users will play the song with play button. All users can write a report, a statement, or ask for information by clicking on the contact button. R-users and S-users can like or dislike options for music recommendations. Also S-users can add the song to their playlist on Spotify. There is a live chat on the main page which is active at the on air time but U-users can not write on chat, they just can read the conversation.


**Podcasts Page**

![Podcast](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Podcasts.jpeg)

* The Podcasts Page includes records of old streams or special conversations about different topics. Users can listen with play buttons.


**Events Page**

![Events](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Events.jpeg)

* The Events Page shows the events or news about the weekly stream program. Users can read every new improvements from this page.


**Sign Up Page**

![SUp](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Sign_Up.jpeg)

* The Sign Up Page is for registration. New users can sign up from this page with their information. After a user logged in, this button will be inactive and show Profile Settings button.


**Sign In Page**

![SIn](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Sign_In.jpeg)

* The Sign In Page includes two different types of log in. First type is ‘Sign in with Spotify’. With this type, users can add the songs to their Spotify playlists. With second type they do not have this feature. Also, in this page there is a link to Sign Up Page and a button for users which forgets his/her password. After a user logged in, this button will be inactive and show his/her nickname.


**Profile Settings Page**

![Profile](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Profile_Settings.jpeg)

* Just S-users and R-users can access this page. It has music recommendations for S-users and R-users. Also they can change their passwords from this page

## Proposed Software Architecture

### Overview

Proposed radio application works on both web and mobile platforms which will be established by a dedicated API on server side which allows mobile platform to use same functionalities, databases in web application. Both web and mobile platform offers user to registration and login system to allow user to use more functionalities that are required authentication. Also, we will take security measures such as captcha in login, register pages, rate-limiting in input submissions, csrf protection in form submissions, general input validation and more. We got three type of user model administrative user, streamer, and standard user but we allow some functionalities to be performed without user authentication such as listening to livestream. After user login we will collect data with permission by asking user to fill up some questions, and passive data collection based on users network data for improving quality of platform and increase user experience. Also platform will have an online chat that can allow to build a community around stream. According collected data, current streamer can decide what to do next, or can give targeted advertisement to audience. In administrative pages streamer can perform given operations easily with user-friendly UI. We are developing modular system this allows us to integrate microservices around base platform and allow developers to easily add new modules and functionalities. We will hosting our server in cloud and scaling with load balancers.

### Hardware/software mapping

We are proposing server client application our application will run on server.

### Persistent data management

In our project, for persistent data management we will use PostgreSQL which is relational database management system.

### Access control and security

We are using builtin Django authentication middleware for user authentication and authenticate decorator. We are storing passwords on database in hashed format and we are enforcing user to use difficult passwords and we are using csrf tokens in required pages to prevent from csrf attacks.

### Global software control

Our software controls handled by used web-framework Django.

### Boundary conditions

Our system is working 7/24 we are proposing client-server application.

# Subsystem Services
## Subsystem Definition:
The characteristics and components of a subsystem are defined to Model 204 by the system manager during a process 
called subsystem definition. The defined options and components are stored in the system file CCASYS. Once a 
subsystem has been defined, all Dictionary users can display the options and components through Dictionary.[1]
    
### Subsystem Design Components:
During subsystem definition, the components listed below can be defined. These components impact various aspects 
of subsystem design. The following table summarizes the required component designations.
    
![image](https://user-images.githubusercontent.com/48567842/70824419-4b8cd280-1df3-11ea-8857-046bb2cff54e.png)
    
    
## Subsystem Procedures
### Types of subsystem procedures
Subsystem development involves writing the collection of procedures that make up a subsystem. Subsystem 
procedures can be categorized as one of four types:
      
![image](https://user-images.githubusercontent.com/48567842/70827676-c60d2080-1dfa-11ea-81b0-ef425811fff9.png)



### Initialization Procedure
The initialization procedure is optional.If a subsystem uses an initialization procedure, the procedure name must 
be specified in the subsystem definition.The initialization procedure stores instructions for tasks you need to 
perform each time the subsystem is initialized. An example of such a task is the initialization of a particular 
work file[1].
     
### Login Procedure
The login procedure performs the start up for each user of an application.The login procedure name must be 
specified in the subsystem definition.Typically, the login procedure is used to store current server table sizes 
in the global variable table for later reference, issue UTABLE commands to set compiler table sizes for the 
subsystem, and set the communication global variable to the name of the procedure that displays an initial 
menu[1].

## Main Processing Procedure 
Main processing procedures perform the specific tasks of the subsystem. There can be as few or as many main 
processing procedures as necessary for the subsystem to perform its tasks. Main processing procedures are not 
specified in the subsystem definition. However, each procedure must follow the procedure naming conventions and 
subsystem coding rules[1].
  
### Main Subsystem Includes:
*  User Management Subsystem
*  Admin Management Subsystem

## User Management Subsystem
This subsystem provides the facilities that covers all the user management functionality.Main use case that comes 
under this subsystem includes:
     
* User Registration
* User Login(With Spotify or normal log in)
* Chatting With Users(Only for registered users)
* Listening to Broadcasts(For registered users or unregistered users)
* Adding Songs to the Spotify playlist that you "like"
  
## Admin Management Subsystem
This subsystem provides the facilities that covers all the admin managament functionality.Main use case that comes 
under this subsystem includes:

* Admin Log in
* Start/Stop Broadcasts
* Change Music
* Ban User
* Create/Delete Announcement
* Create Survey 

## Glossary

API: set of functions used by applications to communicate between other services.

module: is a software component or part of a program that contains one or more routines.

hashes: a salt is random data that is used as an additional input to a one-way function that "hashes" data, a password or passphrase. 

services: is a software distribution model in which a third-party provider hosts applications and makes them available to customers over the Internet.

subsystems: a self-contained system within a larger system.

UI: User-interface

U-users: unregistered users

R-users: registered users

S-users: registered users with Spotify accounts


## Reference

[1] https://m204wiki.rocketsoftware.com/index.php/Application_Subsystem_development#Subsystem_procedures
