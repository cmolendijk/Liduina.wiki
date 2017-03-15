# Meetings
###### This is the place where we give you insight into what we discussed at our meetings. These our the raw notes and the elaboration of these items can be found in the issues.

___
## Minutes Mini Meeting, March 15nd 2016
Christiaan Molendijk (CM) & Johannes Oenema (JO) & Marc van Santen (MvS) & Sandra van Dijk (SvD) & Roelant Dieben (RD)

Agreements:
* 27 March 2017 CM sends to everybody the architecture,
* 3 April 2017 JO and SvD are going to meet to work together on making the agenda Functions,
* 3 April 2017 MvS sends first draft of user interface design to everybody,
* 24 April 2017 RD commits Angular2 boilerplate with a button,
* 24 April 2017 JO and SvD commit two Azure Functions to clean calendars; Outlook, Google Calendar,
* 24 April 2017 20:30 Skype meeting to discuss progress.
___
## Minutes Mini Meeting, Sept 2nd 2016
Sandra van Dijk (SvD) & Roelant Dieben (RD)

* Discussed the architecture of handling requests for actions that are fired from the API backend throught the Azure Servicebus.

From a high-level perspective we aim to do the following:  
  * API is triggered with a button and session id where the session id identifies and authenticates the user  
  * API does DB call, inventorizing which actions should fire  
  * For each action the API queues an actionrequest (actionTypeEnum (calendar, e-mail, etc), buttonActionId, buttonActionParameters) on the service bus
  * The service bus routes the action request to the relevant queue by payload content (actionTypeEnum)  
  * An Azure Function per actionType listens to the relevant queue and requests all payload data that is needed to process the action and queues a specific providerActionRequest  
  * The service bus routes the action request to the relevant queue by payload content (providerActionEnum)  
  * An Azure Function per providerAction listens to the relevant queue and processes the action (i.e. clearing calendar or sending e-mail), logging the end result  
	
TODO  
  * research how payload routing works with the Azure Servicebus (SvD)
  * research how Azure Functions realize efficient database access (RD)  

___
## Feature & Progress meeting August 24 2016
* Discussed architecture design where the App (frontend) communicates with the Backend which in turn handles request using an Azure Service Bus
    * App
        * Xamarin Forms
        * Initially Android only
    * Backend
        * API
        * .NET Core
        * MVC6
    * Azure Service Bus
* We've also decided to rewrite the entire project from scratch so as to improve quality
* Tasks
    * Write communication between App and Backend
    * Fix registration
        * Using OAuth
    * Create button management
        * Users should be able to create buttons for different scenarios, depending on their condition
    * Create functionality to clear schedule
        * Using the Service Bus 
    * Create way to put phone in silence mode
    * Create E-mail template
    * Release to Azure and HockeyApp

___

## Feature & Progress meeting June 7 2016
* History
    * After brainstorming, Liduina was settled on as an idea to enter in the MS Hackathon. The app was supposed to help people who have MS to cancel their appointments, clear their schedules, ask for help with the push of a single button, and such. Not only would the app have to support people with MS, but it would also have to enable those people with caregivers.
    * Ideas were offered during the MS Hackathon by people who helped to organize the event. Such as the opportunity for students who were following courses to become an official MS caregiver to register themselves as volunteers to help people who use the app.
    * A survey was held and administered on an MS forum. The results made clear that people with MS would most like to notify MS caregivers…
* The app will be developed in English because of potential foreign developers helping with development. Later the app will be translated into Dutch using resource files.
* Security is an issue and should be looked at in great detail.
* What is the end product?
    * A general app that is highly customizable to fit people’s needs. Liduina will not only be a mobile app but also a web application in order to make the input of information easier.
    * We’d like to create an app using the newest technologies. Both for ourselves to learn of these new techniques but also to serve as an example for colleagues and peers.
    * Xamarin forms is probably easiest to use now for the mobile app because we can ‘capture’ three platforms with one codebase.
* What next?
    * Registration
        * Has been made (sort of) but it’s not very good…
    * UX
        * There aree wireframes and they will shared on the wiki
    * Put the phone in airplane mode, clear schedule, and send messages with a single push of a button
        * Configure the app to work with Outlook and Gmail.
        * APIs are good but authentication is a bitch…
        * Using Azure ServiceBus to process requests
* How?
    * A team of seven people, both developers and non-developers
    * (Maybe) using Xamarin Testcloud to automate testing
        * Need to look into costs
    * As a matter of fact, need to look into costs for the entire back end. In addition to this, we should think about how we will fund the entire back end and come up with a business case accordingly
    * Tasks
        * Figure out how to release form GitHub to Azure and HockeyApp; Create ServiceBus; Develop some sort of marketing/business strategy
        * Focus on UX
        * Finish PowerPoint and publish to Wiki; Translation; Create Core solution
        * Implement Outlook and Gmail APIs for clearing calendars but could use help with authentication
        * Create screens
        * Figure out how to block incoming calls and messages; Figure out automated testing
        * Figure out a way to send emails, including variables such as names and dates
    * Conduct
        * Feature branches for everyone!
        * Can’t commit to master branch unless already committed to another branch
        * Everyone should help out keeping content on GitHub up to date
        * Try to produce the least amount of shit possible