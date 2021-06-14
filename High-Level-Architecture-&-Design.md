# Table of Contents:
1. [Project Overview](#project-overview)
2. [Design Overview](#design-overview)
3. [Requirements](#requirements)
4. [Dependencies](#dependencies)
5. [Testing](#testing)

# Project Overview
This application is a social media platform on which users may communicate with other users in the form of text messages and either single or multiple image messages with or without captions. Users may also upload and delete their own stories as well as view stories from other users for a duration of 5 seconds. Users that are new to the application will be required to create a new account. Once registered, a user will be able to sign-in and communicate with other users on the application. The application will allow users to view a list of chats that they are a part of and once a chat has been selected, the user will be able to view a history previous messages exchanged. They user may also update their profile information whenever they would like to.

# Design Overview
The application makes use of an Event-Driven architecture, which makes it beneficial for the software system to adjust to any changes made in real time. This architecture pattern ensures great performance and processes components that relate to events occurring at a specific state. 

<img width="1157" alt="Screenshot 2021-06-04 at 19 21 15" src="https://user-images.githubusercontent.com/81515681/121011274-b758bd00-c796-11eb-8ff2-d541201e7b1f.png">

The Talk Time Chap Application Component Receives data and methods from the following components: 
* Registration Page Component 
* Login Page Component 
* Forgot Password Component 
* Chats Component  
* Stories Component 
* Profile Page Component 

The Firebase Database Component provides data and methods to the components mentioned above.  
 
As soon as the Forgot Password Component alerts the Firebase Database Component that a user has forgotten their password, the Firebase Database 
Component will trigger the Email Server Component to send an email to the email address provided do that the user can reset their password. 

# Requirements
Requirements to run this project include:
* Android Studio (version 4.1.3) - using Java
* Firebase Database - uses NoSQL

# Dependencies

**Implementation:**
* 'com.github.bxute:StoryView:v1.0'  
* 'com.android.support:appcompat-v7:29.0.0'
* 'com.android.support.constraint:constraint-layout:2.0.4'
* 'androidx.constraintlayout:constraintlayout:2.0.4'
* 'androidx.legacy:legacy-support-v4:1.0.0'
* 'com.google.firebase:firebase-storage:19.2.2'
* 'com.google.android.material:material:1.4.0-alpha02'
* 'com.google.android.material:material:1.1.0-beta01'
* 'com.android.support:multidex:1.0.3'
* 'androidx.recyclerview:recyclerview:1.2.0'
* 'androidx.appcompat:appcompat:1.2.0'
* 'com.google.android.material:material:1.3.0'
* 'androidx.constraintlayout:constraintlayout:2.0.4'
* 'com.android.support:support-v4:29.0.0'
* 'com.android.support:design:29.0.0'
* 'com.android.support:cardview-v7:29.0.0'
* 'de.hdodenhof:circleimageview:3.1.0'
* 'com.github.bumptech.glide:glide:4.12.0'
* 'gr.pantrif:easy-android-splash-screen:0.0.1'
* 'com.github.3llomi:CircularStatusView:V1.0.2'

**Firebase Implementation:**
* 'com.google.firebase:firebase-auth:20.0.4'
* 'com.google.firebase:firebase-database:19.7.0'
* 'com.google.firebase:firebase-analytics'
* implementation platform('com.google.firebase:firebase-bom:27.0.0')

**Test Implementation:**
* 'junit:junit:4.13.2'
* 'com.android.support.test:runner:1.0.2'
* 'com.android.support.test.espresso:espresso-core:3.0.2'
* 'org.junit.jupiter:junit-jupiter-api:5.2.0'
* 'com.android.support.test:rules:1.0.2'
* 'androidx.test.espresso:espresso-core:3.3.0'
* 'androidx.test:runner:1.3.0'
* 'androidx.test:rules:1.3.0'
* 'com.21buttons:fragment-test-rule:2.0.1'
* 'junit:junit:4.13.2'
* 'androidx.test.ext:junit:1.1.2'
* 'androidx.test.espresso:espresso-core:3.3.0'

**Debug Implementation:**
* 'com.21buttons:fragment-test-rule-extras:2.0.1'

# Testing
Junit is been used to test Java code that has no dependancy on Android Studio.
We are using the Espresso testing framework, provided by AndroidX Test, provides APIs for writing UI tests to simulate user interactions within a single target app.
