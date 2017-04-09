In this part of our wiki we share all of our documentation about the architecture of our application. Including all the choices we have made during the development of Liduina.

### Summary
1. [The Big Picture](#1-the-big-picture)
1.1. [Communication between App and Back-end](#11-communication-between-app-and-back-end)
1.2. [Back-end API, conductor & services](#12-back-end-api-conductor--services)
1.3. [Back-end Security](#13-back-end-security)
4. [Functions](#4-functions)  
4.1. [Register App](#41-register-app)  
4.2. [Register Buttons](#42-register-buttons)  
4.3. [Clear Appointments](#43-clear-appointments)  
5. [Technologies](#5-technologies)
  
## 1 The big picture
This section describes the big picture of the Liduina app.  
  
![Big overview picture](https://github.com/cmolendijk/Liduina/blob/master/Documentation/DrawIO/Big-Picture.jpg?raw=true)
  
As you see the user communicates trough a mobile device. All actions that the user can do will be processed at the back-end. If necessary the back-end will communicate with external providers like Google calendar or Microsoft Office 365.  
The app will now as minimal as possible about the functionality that it can preform. All businesses logic and communication with external providers will be done through the back-end.
All calls to the back-end will be asynchroon. This in effort to minimize the idle time of the app.
  
### 1.1 Communication between App and back-end
  
### 1.2 Back-end API, conductor & services
  
### 1.3 Back-end Security
All actions will be validated before execution.
All communication between the App and the back-end will be over HTTPS. 
  
  
  
## 4 Functions
  
### 4.1 Register App
  
### 4.2 Register Buttons
  
### 4.3 Clear Appointments
  
  
  
## 5 Technologies
**Back-end**
* .NET Core
* C#
* Azure Functions

**Mobile app**
* Cordova
* Angular 2
* SystemJS
* Typescript