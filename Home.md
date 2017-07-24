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

The goal of the GERMS app is to facilitate GERMS (Georgetown Emergency Response Medical Service) daily operations by providing a more detailed location of the patient being picked up, information about what bystanders can do while waiting for the EMS service to arrive, and information regarding who and when GERMS will arrive. 

#### Audience
[who is this app targeting?]

The app is targeting students of Georgetown who want to call GERMS.

#### Experience
[how will your users interact with this app?]

The app will be used when a user wants to call GERMS.
User puts in phone number to verify. Then can call GERMS, call 911, or go to more info to get info about what bystanders can do while waiting for EMS to come.
EMS provider signs in, looks at feed for patients close to them. Provider picks one and gets step by step directions to his/her location.


[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
USER Side:
On-Boarding: phone number verification
Home Screen: call GERMS button. Navigation bar with call 911 button, home button, more info button
911 button calls 911, home button gets you to GERMS button page, more info button goes to bystander guide screen
Bystander Guide Screen: list of tips and information regarding what bystanders can do while waiting for EMT to arrive
Maps Screen: after GERMS is called, uber style map appears displaying the fastest route GERMS can take to your location, ETA, name of EMT arriving, call EMS provider button, call 911 button. When EMT arrives, EMT will press button signaling patient was met and return to home screen.

EMS Side:
Home Screen: Sign in with Georgetown email. If not registered in GERMS email group, then display "User not found. Please sign in with your Net ID if you are a GERMS EMT.
Live Feed Screen: Table view with cells including the location of patient, time call was dialed, distance from EMT to patient, status of case (open, EMT dispatched, completed), accept patient button (to signal that an EMT will take the patient)
Maps Screen: step by step directions to patient location (Apple maps style), navigation bar with call dispatcher button, call patient button, etc.? When EMT has reached location, button signaling that the EMT has met the patient. Return to Live Feed Screen


#### External services
* [list which APIs or external services will your app use?]

CoreLocation
Map Kit
Sinch (phone number verification)

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
* View Controllers
  * [list all view controllers you will need]
UserHomeScreenViewController
UserMapViewController
UserBystanderGuideViewController
EMTSignInViewController
EMTNewsFeedViewController
EMTMapsViewController

* Other Classes
  * [list any other classes you will need]

#### Data models
* [list all Firebase data models your app will need]
Firebase

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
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