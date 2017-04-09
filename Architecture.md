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
The app will know as minimal as possible about the functionality that it can preform. All businesses logic and communication with external providers will be done through the back-end.
All calls to the back-end will be asynchroon.
  
### 1.1 Communication between App and back-end
Communication between te app and the back-end goes through an Representational state transfer (REST) webservice. This will be an ASP.NET Core 1.1 MVC Aplication. The application will be build conforming the REST standards. Therefor it will implement fucntionality through the GET, POST, PUT and DELETE functions.  
  
The communication will take place through default defined messages. Below are the request and response message defined in Json and C#.
  
#### 1.1.1 Request Message
This section describes the default communication between the Liduina app and the back-end.

![Communication overview picture](https://github.com/cmolendijk/Liduina/blob/master/Documentation/DrawIO/Communication-App-BackEnd.jpg?raw=true)

When the app request something of the back-end it will be implemented with a POST method. The message the app sends to the back-end will always have the same format. Below is te default message.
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
  
By making Request having a generic data type we have the oppertunity to override this when needed.
  
#### 1.1.2 Response Message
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
By making Response having a generic data type we have the oppertunity to override this when needed. All function errors (like 'Could not find button') will be given back as an message in the ErrorMessage list. All technical errors (like 'Could not connect to the database') will result in a HTTP 500 error.
  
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