# Project Overview
This application is a social media platform on which users may communicate with other users in the form of text, images and videos (images with text). Users that are new to the application will be required to create a new account. Once registered, a user will be able to sign in and communicate with other users on the application, provided that the user has the correct contact details of the user he/she would like to communicate with. The application will allow users to view a list of chats that they are a part of and once a chat has been selected, the user will be able to view all previous messages exchanged.  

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
     'androidx.appcompat:appcompat:1.1.0'
     'com.google.android.material:material:1.1.0'
     'androidx.constraintlayout:constraintlayout:1.1.3'
     'androidx.annotation:annotation:1.1.0'
     'junit:junit:4.+'
     'androidx.test.ext:junit:1.1.1'
     'androidx.test.espresso:espresso-core:3.2.0'
     'androidx.navigation:navigation-fragment:2.2.2'
     'androidx.navigation:navigation-ui:2.2.2'
    'com.squareup.okhttp3:okhttp:4.3.1'

# Testing
Junit is been used to test Java code that has no dependancy on Android Studio.
We are using the Espresso testing framework, provided by AndroidX Test, provides APIs for writing UI tests to simulate user interactions within a single target app.
