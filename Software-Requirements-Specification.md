# Software Requirements Specification

# Table of Contents

* [Vision Statement](#vision-statement)
* [Feature List](#feature-list)
* [UML use Case Diagram](#uml-use-case-diagram)
* [UML Class Diagrams](#uml-class-diagrams)
* [UI Sketches](#ui-sketches)
* [Key use cases](#key-use-cases)
* [Architecture](#architecture)

## Introduction

This document provides detailed information about the requirements of the radio system softwares. It will include the vision statement and domain analysis regarding the project. As well as designs and detailed description of the system for both mobile and web platforms.

## Vision Statement

We aimed to develop a fast, interactive, and user-friendly online radio application that works on both web and mobile platforms. Our platform will use modern solutions and functionalities such as analyzing the audience and improving our user experience based on it. Minimalist and responsive design to improve usability. Scalable server infrastructure to handle the incoming traffic using modern solutions.

## Feature List

* We'll be using SAM2 as mixer. Admin(streamer) will use this dj mixer for streams. Admin can add playlists, add songs, talk with listeners, change the voice etc.

* We'll be implementing a stream player. Both registered and unregistered users of application can listen streams. 

* Our log in system will have e-mail verification.
 
* We’ll be implementing live chat system. Both registered and unregistered users can read the chat, but just registered users can write to the chat.

* We'll be implementing song recommendation algorithm which based on users' likes or dislikes for songs.

* We’ll be adding a choice for Spotify registration. When a user logs in with Spotify, they can add songs to their playlists.

* Users will be able to make changes and see song recommendations from his/her profile settings page.

* We'll be implementing a live survey system. Admin(Streamer) can share a live survey with multiple choices at live stream time.

* (optional) We’ll be implementing a event recommendation system according to the location of the user. We will send notifications to user when an event is close.

* (optional) We’ll be implementing a talking system(voice chat) between admin(streamer) and user(listener). When admin wants, he/she can invite user for talk. 

* (optional) We’ll be gathering user analytics for system improvements (For example: Age, gender, profession)


## Domain Analysis

The main objective of this project is to allow a fast access, user-friendly application for radio users/listeners as they listen to the live radio broadcast station. Users have the opportunity to become a Rad.io member by signing up to the website/mobile application for free. By being a Rad.io member, you will have many more features like joining our live chat while streaming where you can connect and communicate with other Rad.io members or even with our Rad.io host! We will also be having spotify integration for music lovers where you can use your spotify accounts to listen and recommend your favorite songs to others and so more other features.

## UML Use Case Diagram

**Actor(s)**
User: The user is a person who download the application and uses it. For using the application, user must accept the Cookies once to allow identify users and save site login information. The user can register to the website to become a member of Rad.io to gain more features. The user must accept terms and conditions and must verify their account through email.

**Stakeholder(s)**
Project Advisor: The project advisor is responsible for delivering the project on time and on a given budget. They usually work together and guide the team that develops the project so that the goals in the project can be fulfilled correctly.

**The Project Manager's** goals are; To follow the project and check if it is done as requested. To ensure that the risks and problems are properly handled. Working with the group to motivate them and give the necessary support.

**Project Development Team**: It is a team of people who design the project given by the project advisor according to the desired characteristics and who play an active role in the project by working together within the project.

**The Project Development Team's** goals are; To make the project timely and correctly. To be able to complete the project in accordance with the quality and rules as much as possible. [3]

**User**: The user is the person who will use the project after the project is finished. User is the person who gives an idea to the project developer about the needs of the project and be reference in the project development process. The User’s Goals are;

* Accessing the desired radio station in a fast way.
* Self entertaining by chatting with other members/radio host.
* Accessing spotify songs and sharing it among other members.

**Use Case Diagram**
Figure 1 presents a use case diagram for the Rad.io application. The system shows the operations that end users can perform.

![Use case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/UML/use-casediagram.png)

Figure 1. Rad.io application Use case Diagram

**Brief Description of Use Case Diagram**

The use-case diagram shows us the web pages that the user and radio host can access. The user can register to the website to gain more features, non-members can also access the website but cannot have the extra features. As shown, when the user accesses the "Live Radio station page" he/she can see the features but cannot use them unless they are registered to the system. Non-members can read the live chat messages but won't able to chat with other members, they can see surveys but cannot participate, and so on. The radio host has the opportunity to take control of actions and operations over the live chat, spotify integration, and online survey during live streaming of the station. 

## UML Class Diagrams

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/UML/classdiagram.png)

## UI Sketches

![UI](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Rad.io_ui2.jpg)

## Key use-cases
* ### Membership Use Case:
 
  * User Registration(Normal or with Spotify)
  * User Agreement
  * Login
  * Check Information About User
  * Login Failed
  * Change Password

### Brief Description:
  Using this application requires an accout.If users don't have an accout they can create an account by pressing "Sign 
  in" button.Users who want to use the Rad.io application, has to create an account to use main feature like chat with 
  other users.
     
    ### Step-By-Step Description:
     
     1)When users want to use Rad.io app, first they need to download from App Store or Google Play Store.Also users can
       access Rad.io from the Web Platform.After reaching the app they can listen to broadcasts, view chat but have 
       register to Rad.io for more features.
     
     2)In registration part user has to write their informations about themselves like username, e-mail, password 
       etc.After writing e-mail , verification about registration will be sent to their e-mail address and user confirms 
       this to continue Rad.io app.

     3)After confirmation , users can use the full features of Rad.io app like chat with other users, adding songs to 
       Spotify account(if they entered with the Spotify registration).
     
     4)After registration, users can log in to the app but if they forget their password, they will be able to change 
       password.
  
* ### Dashboard Use Case:
  
  * Annoucements
  * Survey Result
  * Statistics

### Brief Description:
  In Dashboard, users will be able to see the statistics ,announcements about site, musics and time of 
  broadcasts.Also they will be able to know the results of the surveys that they voted or others' vote.

  
* ### Host Use Case:

   * Log in for Admin
   * Star/stop broadcast
   * Change Music
   * Ban User
   * Create/Delete Announcement
   * Create Survey

### Brief Description:
   Admin of the system has to log in to make changes like adding/deleting announcements.He/she can arrange the time for 
   broadcast and start/stop it.In broadcats there will be a chat for users.If some of users disrespect(or worse) to other 
   users, admin will be able to ban those users.Also during broadcast or later admin will be able to create survey for 
   songs, etc.

## Architecture

We propose a web and mobile application. Our mobile part will use Flutter and backend will use Django framework which is high-level Python Web framework that encourages rapid development and clean, pragmatic design, and PostgreSQL as relational database management system, and we will deploy our application behind Nginx in cloud a platform.

Backend:
* Python, Django

Mobile:
* Flutter, Android Studio, Xcode

Frontend:
* Bootstrap, Materialize CSS

Database:
* PostgreSQL

Deployment:
* Docker, Google Cloud, Nginx

## Reference 

[1] CankayaUniversity/ceng-407-408-2018-2019-Route-Finder <<Template>> https://github.com/CankayaUniversity/ceng-407-408-2018-2019-Route-Finder/wiki/Software-Requirements-Specification-(SRS)
