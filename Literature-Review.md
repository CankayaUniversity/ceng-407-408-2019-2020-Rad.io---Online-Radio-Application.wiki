# Literature Review
## Table of Contents
* [Abstract](#abstract)
* [Introduction](#introduction)
* [The Rad.io Application](#application)
    1. [Mobile Platform](#mobile)
        * [What is Django](#django)
    2. [Web Platform](#web)
        * [What is Flutter](#flutter)
* [Expected Problems and Alternative Solutions](#expected)
    1. [Server downtime](#downtime)
    2. [Stream delays](#delay)
* [Conclusion](#conclusion)
* [Reference](#reference)
## Abstract<a name="abstract"></a>
The internet usage has grown rapidly over the years and radio stations wanted to keep and increase it's user base so, online radios became a thing. This new medium comes with new advantages, such as analyzing the listening audience's demographics; active user count, age, gender, geolocation, behavior (is it previous user or new user), user agent info, music taste and so on. Data like this allows online radio to give much more quality content, targeted advertising. By this way, online radio attracts more users and keeps the current user. Along with good sides, online radio brings its technical difficulties like keep the server uptime to maximum, balance the incoming traffic. Luckily there are technologies and methods to overcome this issues for instance using reverse proxy servers with multiple backend servers. 

## 1. Introduction<a name="introduction"></a>

Internet radio (also web radio, net radio, streaming radio, e-radio, IP radio, online radio) is a digital audio service transmitted via the Internet. Broadcasting on the Internet is usually referred to as webcasting since it is not transmitted broadly through wireless means. It can either be used as a stand-alone device running through the internet, or as a software running through a single computer [1]. Internet radio is being evolved day by day, new features are being added and new researches have been developed.  It is these advancements in wireless telephony and other devices that led us to radio becoming the broadcasting medium we enjoy today. Radio as a broadcasting medium brought with it important cultural consequences that must be considered when examining the future of radio in today’s context. 

The internet radio involves a streaming media, presenting listeners with a dynamic stream of audio that cannot be paused or replayed, much like FM/AM radios that are found in cars. Internet radio includes both mobile application and web application. In these days, mobile applications are having a better advantage in comparison to website radio streaming services. Here are some of the major advantages

According to XappMedia [2] research, mobile radio has oblivious strong trends in the future:

* 79% of music listening time occurs on internet radio.
* Internet radio users would grow to 183 million in 2018.
* 95% of internet radio listeners access it via mobile.
* 67% of all music listeners access streaming services weekly.
* over $4 billion profit only by advertising (subscription is not included).

## 2. The Rad.io Application<a name="application"></a>
We have come a long way since the old radios.In radios(AM/FM) use signals to recognize the particular waves for broadcast and users need to have device to listen to it.With the development of technology, usage of old radios have decreased , but the logic behind the radio is the same:transmitting signals through the air.
Today's technology gives us a opportunity to listen to radio without any extra device.And we can develope application about radio and our aim is to do that.

Our application will be for mobile and web platform.In Rad.io app, users will be able to listen to live radio broadcasts and chat each other.Those are the main features for our application.Also this app will include many features ,some of them:
    
    1. Membership:
        * Users have to log in this app to listen to broadcasts and chat with other users.
    
    2. Live Surveys:
        * Users can vote the songs.

    3. Adding songs to Spotify:
        * If users like the songs they listened to, they can add songs to their Spotify pressing "like" button.

#### 2.1 Mobile Platform<a name="mobile"></a>

The radio application for the mobile platform will include mobile services as well as a mobile application development framework for the UI which will be programmed using Dart. The framework used to develop the mobile app UI is Flutter.

#### What is flutter ?<a name="flutter"></a>

Flutter is a cross-platform mobile application development framework developed by Google that can be used for iOS and Android and is programmed using Dart programming language. 

To develop Flutter applications, you will need an IDE apparently, some examples for Flutter IDEs are Visual Studio Code, IntelliJ, Andriod Studio, etc.. Such IDEs work on developing Android applications only, unfortunately, as for iOS development, we will need to have a Macintosh device to be able to develop a mobile application for iOS. iOS devices need Xcode IDE which is only available on Mac devices. In addition, other tools will be needed like Xcode simulator and Android emulator to display the UI of the mobile applications. 
 

#### 2.2 Web Platform<a name="web"></a>

The radio application for web platform will include web services to allow radio broadcasting among listeners as well as a web application webpage which will be coded using Django as our back-end and as for the front-end we will use HTML, CSS, Bootstrap and other frameworks & libraries needed for the design.

#### What is Django?<a name="django"></a>

Django is a free and open source web application framework written in Python. A framework is nothing more than a collection of modules that make development easier. They are grouped together, and allow you to create applications or websites from an existing source, instead of from scratch.

This is how websites - even simple ones designed by a single person - can still include advanced functionality like authentication support, management and admin panels, contact forms, comment boxes, file upload support and more. In other words, if you were creating a website from scratch you would need to develop these components yourself. By using a framework instead, these components are already built, you just need to configure them properly to match your site.[3]

## 3. Expected problems and alternative solutions<a name="expected"></a>

Since we will work for both mobile and web platforms, we may encounter different problems. 

## Server Downtime<a name="downtime"></a>

### What is downtime?

Downtime refers to periods of time during which a computer system, server or network is shut off or unavailable for use. 

### What causes downtime?

**1. Human Error**

Various studies over the last several years have placed human error as  most frequent causes of server downtime. Whether through accident or negligence, many of the highest profile service outages of the last few years can be directly traced back to human error. 

**2. Cyberattack**

One of the high-profile downtime causes, cyberattacks usually make big headlines when they occur. Network vulnerabilities create opportunities for hackers to infiltrate systems, allowing them to steal data, shut down applications, and lock out users with ransomware. Even if a system is relatively secure, it may still be vulnerable to a distributed denial of service (DDoS) attack that can paralyze and crash servers that aren’t prepared to withstand the traffic spike.

**3. Equipment Failure**

Sometimes equipment just breaks. It’s an unpleasant truth, but data center physical infrastructure is always vulnerable to failure of some kind, making it one of the leading causes of downtime.

**4. Software Failure**

Although less common than hardware failures, network systems are only as effective as the software they’re running. When operating systems are updated with patches that haven’t gone through proper testing, entire applications can become corrupted and bring networks screeching to a halt. However, outdated software is often just as problematic because it lacks current security measures or drivers to keep high traffic networks up and running.[5]

## Stream Delays <a name="delay"></a>

### What is stream delay?

Stream delay is synchronization problem between streamer and stream. If sound outs from the source later than streamer's speech, it is a delay.

### What causes stream delays?

In radio and television, broadcast delay is an intentional delay when broadcasting live material. Such a delay may be short (often seven seconds) to prevent mistakes or unacceptable content from being broadcast. Longer delays lasting several hours can also be introduced so that the material is aired at a later scheduled time (such as the prime time hours) to maximize viewership. Tape delays lasting several hours can also be edited down to remove filler material or to trim a broadcast to the network's desired run time for a broadcast slot, but this isn't always the case. [4]

## 4. Conclusion<a name="conclusion"></a>

Nowadays, internet radio concept is getting more popular than analog radio concept because of the technology. Nearly, everyone have internet connection with themselves all day long and they can reach internet easier. Having an innovative infrastructure for an internet radio might be advantageous for us in the radio sector. For using this advantage as a chance, we are developing a internet radio with a different point of view. At the end of the day, main components from the analog radio and innovative ideas from computer and multimedia technologies will lead our project.

## 5. Reference<a name="reference"></a>
[1] https://en.m.wikipedia.org/wiki/Internet_radio

[2] https://xappmedia.com/wp-content/uploads/2015/01/Internet-Radio-Trends-Report-2015_january.pdf

[3] https://www.pythonforbeginners.com/learn-python/what-is-django/

[4] https://en.wikipedia.org/wiki/Broadcast_delay

[5] Banta T. Vxchange. Retrieved September 27, 2019, from https://www.vxchnge.com/blog/common-causes-of-server-downtime
