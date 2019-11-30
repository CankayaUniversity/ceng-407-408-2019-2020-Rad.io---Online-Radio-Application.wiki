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

This document provides detailed information about the requirements of the radio system softwares. It will include the purpose and scope regarding the project. As well as designs and detailed description of the system for both mobile and web platforms.

## Vision Statement

We aimed to develop a fast, interactive, and user-friendly online radio application that works on both web and mobile platforms. Our platform will use modern solutions and functionalities such as analyzing the audience and improving our user experience based on it. Minimalist and responsive design to improve usability. Scalable server infrastructure to handle the incoming traffic using modern solutions.

## Feature List


## Domain Analysis

The main objective of this project is to allow a fast access, user-friendly application for radio users/listeners as they listen to the live radio broadcast station. Users have the opportunity to become a Rad.io member by signing up to the website/mobile application for free. By being a Rad.io member, you will have many more features like joining our live chat while streaming where you can connect and communicate with other Rad.io members or even with our Rad.io host! We will also be having spotify integration for music lovers where you can use your spotify accounts to listen and recommend your favorite songs to others and so more other features.

## UML Use Case Diagram

![Use case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/UML/use-casediagram.png)

## UML Class Diagrams

![](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/UML/classdiagram.png)

## UI Sketches

![UI](https://github.com/CankayaUniversity/ceng-407-408-2019-2020-Rad.io---Online-Radio-Application/blob/master/Rad.io_ui2.jpg)

## Key use-cases
* ### Membership Use Cases:
 
  * User Registration
  * User Agreement
  * Login
  * Check Information About User
  * Login Failed
  * Change Password

### Brief Description:
  Using this application requires an accout.If users don't have an accout they can create an account by pressing "Sign 
  in" button.Users who want to use the Rad.io application, has to creat an account to use main features like listening live 
  broadcast and chat with other users.
  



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
