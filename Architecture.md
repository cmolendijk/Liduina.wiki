In this part of our wiki we share all of our documentation about the architecture of our application. Including all the choices we have made during the development of Liduina.  
  
> **_This document and the code of Liduina are under continuous changes. We will do our utmost best to keep this document and the code in sync. Unfortunately, we can not guarantee this!_**  

### Summary
1. [The Big Picture](#1-the-big-picture)  
1.1. [Communication between App and Back-end](#11-communication-between-app-and-back-end)  
1.2. [Back-end API, conductor & services](#12-back-end-api-conductor--services)  
1.3. [Back-end Security](#13-back-end-security)  
2. [Functions](#2-functions)  
2.1. [Register App](#21-register-app)  
2.2. [Register Buttons](#22-register-buttons)  
2.3. [Clear Appointments](#23-clear-appointments)  
3. [Technologies](#3-technologies)
  
____
  
# 1 The big picture
This section describes the big picture of the Liduina app.  
  
![Big overview picture](https://github.com/cmolendijk/Liduina/blob/master/Documentation/DrawIO/Big-Picture.jpg?raw=true)
  
As you see the user communicates trough a mobile device. All actions that the user can do will be processed at the back-end. If necessary the back-end will communicate with external providers like Google calendar or Microsoft Office 365.  
The app will know as minimal as possible about the functionality that it can preform. All businesses logic and communication with external providers will be done through the back-end.
All calls to the back-end will be asynchronous.
  
## 1.1 Communication between App and back-end
This section describes the default communication between the Liduina app and the back-end.

![Communication overview picture](https://github.com/cmolendijk/Liduina/blob/master/Documentation/DrawIO/Communication-App-BackEnd.jpg?raw=true)

Communication between the app and the back-end goes through a Representational state transfer (REST) web service. This will be an ASP.NET Core 1.1 MVC Application. The application will be build conforming the REST standards. Therefor it will implement functionality through the GET, POST, PUT and DELETE methods.  
  
The communication will take place through default defined messages. Below are the request and response message defined in JSON and C#.
  
### 1.1.1 Request Message
When the app request something of the back-end, it will be implemented with a POST method. The message the app sends to the back-end will always have the same format. Below is the default message.
**JSON:**  
```json
{  
  "ClientIdentifier": "1aae27c4cf50416fa16b5b8f65d35491",  
  "Data": {  
	"Action": "Pushed_Button",  
	"ActionIdentifier": "370da62757f04b87b8c26d41da4136ed",  
	"Value": null  
  }  
}
```
**C#:**  
```csharp
public class RequestData
{
	public string Action { get; set; }
	public string ActionIdentifier { get; set; }
	public string Value { get; set; }

	public RequestData()
	{
		Action = "Pushed_Button";
		ActionIdentifier = "370da62757f04b87b8c26d41da4136ed";
	}
}

public class Request<TData>
	where TData : RequestData
{
	public string ClientIdentifier { get; set; }
	public TData Data { get; set; }

	public Request()
	{
		ClientIdentifier = "1aae27c4cf50416fa16b5b8f65d35491";
		Data = default(TData);
	}
}
```
  
By making Request having a generic data type we have the opportunity to override this when needed.
  
### 1.1.2 Response Message
**JSON:**
```json
{
  "HasErrors": false,
  "ErrorMessages": null,
  "Data": {
	"Values": [
	  "{ id: 1aae27c4cf50416fa16b5b8f65d35491, name: 'Button a' }",
	  "{ id: 1aae27c4cf50416fa16b5b8f65d35491, name: 'Button a' }"
	]
  }
}
```
**C#:**
```csharp
public class ResponseData
{
	public IEnumerable<string> Values { get; set; }

	public ResponseData()
	{
		Values = new List<string> { "{ id: 1aae27c4cf50416fa16b5b8f65d35491, name: 'Button a' }", "{ id: 1aae27c4cf50416fa16b5b8f65d35491, name: 'Button a' }" };
	}
}

public class Response<TData>
	where TData : ResponseData
{
	public IEnumerable<string> ErrorMessages { get; set; }
	public TData Data { get; set; }
	public bool HasErrors 
	{ 
		get 
		{ 
			return ErrorMessages.Any(); 
		}
	}

	public Response()
	{
		HasErrors = false;
		Data = default(TData);
	}
}
```
By making Response having a generic data type we have the opportunity to override this when needed. All function errors (like 'Could not find button') will be given back as a message in the ErrorMessage list. All technical errors (like 'Could not connect to the database') will result in a HTTP 500 error.
  
## 1.2 Back-end API, conductor & services
The Linduina back-end exist of minimal three parts. Below is the default request & response trought the three parts.
  
![Api Conductor & services overview picture](https://github.com/cmolendijk/Liduina/blob/master/Documentation/DrawIO/API-Conductor-Services.jpg?raw=true)

_* Out-of-the-box Azure functionality._
  
### 1.2.1 API
The first part is the API. The API receives all the requests and validate them. If the request is valid it send a message to the conductor. Only with data request it will reach out to the correct cache or responsible service to response directly.  
  
**Responsibilities:**
* Validate ClientIdentifier against registerd clients;
* Send notification to Conductor;
* Update client about action is done;
* Give client requested data with data request;
  
### 1.2.2 Conductor
The conductor orchestrates  what needs to be done. According the configuration, the conductor sends out the correct messages. When a service is done, it notifies the conductor and he will response back to the application through a direct connection or trough Push Notification.  
  
**Responsibilities:**
* Validate if client is allowed to perform this function based on ClientIdentifier;
* Send all registerd actions to all servers topics;
* Collect all responses from services;
* Send notification if all responses are collected;
  
### 1.2.3 Services
The services are separated services responsible for a small part of the application. You get all little services for each function. All functions will be separated documented in chapter 2.  
  
**Responsibilities:**
* Execute services action;
* Send response to conductor;
  
## 1.3 Back-end Security
All actions will be validated before execution.
All communication between the App and the back-end will be over HTTPS. 
  
____
  
# 2 Functions
  
## 2.1 Register App
  
## 2.2 Register Buttons
  
## 2.3 Clear Appointments
  
____
  
# 3 Technologies
**Back-end**
* .NET Core
* C#
* Azure Functions

**Mobile app**
* Cordova
* Angular 4
* SystemJS
* Typescript