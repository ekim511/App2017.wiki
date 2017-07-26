Welcome to the App2017 wiki!

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective
[explain the goal of the app]

The goal of the GERMS app is to facilitate GERMS (Georgetown Emergency Response Medical Service) daily operations by providing a more detailed location of the patient being picked up, information about what bystanders can do while waiting for the EMTs to arrive, and information regarding who and when the EMTs will arrive. 

#### Audience
[who is this app targeting?]

The app is targeting students of Georgetown who want to call GERMS. 

#### Experience
[how will your users interact with this app?]

The app will be used when a user wants to call GERMS. When first downloading the app, a user puts in their phone number to verify identity. Then can call GERMS, call 911, or go to more info to get info about what bystanders can do while waiting for EMS to come. EMT signs in, looks at feed for patients close to them. EMT picks one and gets step by step directions to his/her location.


[Back to top ^](#)

---

### Technical

#### Screens
USER SIDE:
* On-Boarding: phone number verification
* Home Screen: call GERMS button. Navigation bar with call 911 button, home button, more info button
911 button calls 911, home button gets you to GERMS button page, more info button goes to bystander guide screen
* Bystander Guide Screen: list of tips and information regarding what bystanders can do while waiting for EMT to arrive
* Maps Screen: after GERMS is called, uber style map appears displaying the fastest route GERMS can take to your location, ETA, name of EMT arriving, call EMS provider button, call 911 button. When EMT arrives, EMT will press button signaling patient was met and return to home screen.

EMS SIDE:
* Home Screen: Sign in with Georgetown email. If not registered in GERMS email group, then display "User not found. Please sign in with your Net ID if you are a GERMS EMT.
* Live Feed Screen: Table view with cells including the location of patient, time call was dialed, distance from EMT to patient, status of case (open, EMT dispatched, completed), accept patient button (to signal that an EMT will take the patient)
* Maps Screen: step by step directions to patient location (Apple maps style), navigation bar with call dispatcher button, call patient button, etc.? When EMT has reached location, button signaling that the EMT has met the patient. Return to Live Feed Screen


#### External services
* Firebase
* CoreLocation
* Map Kit / Google Maps
* Sinch (phone number verification)

#### Views, View Controllers, and other Classes
* Views
  * PaitentCell in EMTNewsFeedViewController: displays patient location, time of call, distance from EMT, status of case (open, dispatched, completed), accept patient.
* View Controllers
(all have GERMS header cell with logo of GERMS)
  * UserVerificationViewController: input phone number, and verify with Sinch
  * UserHomeScreenViewController: has call GERMS button, navigation tab controller with 911 button, home button, info button
  * UserMapViewController: outputs map/location of EMT
  * UserBystanderGuideViewController: output text with info of bystander guide
  * EMTSignInViewController: Sign in with Georgetown ID for GERMS EMT
  * EMTNewsFeedViewController: display cells for each patient
  * EMTMapsViewController: outputs map/directions form EMT to patient

* Other Classes
  * INTERNAL SERVICES, EXTENSIONS, ETC


#### Data models
* EMS Request

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* MONDAY: App Design Document (9-5)
* TUESDAY: Learn how to implement phone number verification and apple maps for directions (9-12), Phone call with GERMS leadership (12-12:30), Finalize wireframe with GERMS input (1-2), Start user side storyboard (2-5).
* WEDNESDAY: Setup logic of call GERMS button (1-3), Setup navigation tab controller and respective view controllers, Figure out how to get direction info and display in a table view (3-5).
* THURSDAY: Finish display of table view of directions in MapsViewController (9-11), Draw out app architecture (11-12), Format table view of directions and view for info about EMT picking up patient + ETA (1-4), Figure out structure of users (EMT vs. user vs. admin)(4-5).
* Friday: Implement phone number verification/creating accounts from phone numbers (9-5).
#### Week 2
_finishing a usable build_
* MONDAY: Find/figure out how to have live locations of two different users as both the origin and destination (9-12).  
* TUESDAY:
* WEDNESDAY:
* THURSDAY:
* FRIDAY: Fill UserBystanderGuideViewController with GERMS created content.
* [goals for the week, should be finishing a usable app]

#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)