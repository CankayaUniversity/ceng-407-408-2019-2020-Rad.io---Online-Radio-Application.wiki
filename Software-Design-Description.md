# Software Design Description

## Table of Contents
* [Introduction](#introduction)
  * [Design Goals](#design-goals)
  * [Definitions, acronyms, and abbreviations](#definitions)
  * [Overview](#overview)
* [Proposed software architecture](#proposed-software-architecture)
* [Subsystem services](#subsystem-services)
* [Glossary](#glossary)

## Introduction

#### Design Goals 
***


#### Definitions, acronyms, and abbreviations
***

#### Overview
***


## Proposed Software Architecture

### Overview

Proposed radio application works on both web and mobile platforms which will be established by a dedicated API on server side which allows mobile platform to use same functionalities, databases in web application. Both web and mobile platform offers user to registration and login system to allow user to use more functionalities that are required authentication. Also, we will take security measures such as captcha in login, register pages, rate-limiting in input submissions, csrf protection in form submissions, general input validation and more. We got three type of user model administrative user, streamer, and standard user but we allow some functionalities to be performed without user authentication such as listening to livestream. After user login we will collect data with permission by asking user to fill up some questions, and passive data collection based on users network data for improving quality of platform and increase user experience. Also platform will have an online chat that can allow to build a community around stream. According collected data, current streamer can decide what to do next, or can give targeted advertisement to audience. In administrative pages streamer can perform given operations easily with user-friendly UI. We are developing modular system this allows us to integrate microservices around base platform and allow developers to easily add new modules and functionalities. We will hosting our server in cloud and scaling with load balancers.

### Hardware/software mapping

We are proposing server client application our application will run on server.

### Persistent data management

In our project, for persistent data management we will use PostgreSQL which is releational database management system.

### Access control and security

We are using builtin django authentication middleware for user authentication and authenticate decorator. We are storing passwords on database in hashed format and we are enforcing user to use difficult passwords and we are using csrf tokens in required pages to prevent from csrf attacks.

### Global software control

Our software controls handled by used web-framework django.

### Boundary conditions

Our system is working 7/24 we are proposing client-server application.

## Subsystem Services

## Glossary

API: set of functions used by applications to communicate between other services.

module: is a software component or part of a program that contains one or more routines.

hashes: a salt is random data that is used as an additional input to a one-way function that "hashes" data, a password or passphrase. 

services: is a software distribution model in which a third-party provider hosts applications and makes them available to customers over the Internet.

subsystems: a self-contained system within a larger system.

UI: User-interface
