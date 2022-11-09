A place for meeting documentation.

# Recurring meetings
* Wed, 12:15-13:45: Team Meeting
* Dailies?

# Meeting documentation

## Team Meeting (09.11.22)

### Participants
Team + Mr. Wieland Eckert 
### Team members joined the meeting
  * Robert Balink (SM)
  * Dev Darshan Kasthuri Umashankar (PO)
  * Saber Jelodari (PO)
  * Jens Wächtler (SD)
  * Leander Tolksdorf (SD)
  * Leon Jünemann (SD)
  * Nicolas Kolbenschlag (SD)
  * Ingrid Münch (SD)
  * Marcel Schöckel (SD)
  * Philipp Kramer (SD)

### Meeting minutes
* Sprint 3 release was successful with few adjustments.
* Use of 3 components for product accepted.
* User stories were discussed and appropriate changes were made.


## Team Meeting (02.11.22)

### Participants
Team + Wieland Eckert + Julia Krause + Giovanna Luisi
### Team members joined the meeting
  * Robert Balink (SM)
  * Dev Darshan Kasthuri Umashankar (PO)
  * Saber Jelodari (PO)
  * Jens Wächtler (SD)
  * Leander Tolksdorf (SD)
  * Leon Jünemann (SD)
  * Nicolas Kolbenschlag (SD)
  * Ingrid Münch (SD)
  * Marcel Schöckel (SD)
  * Philipp Kramer (SD)


### Questions

* Three dockers compile files, which build in local docker file. Do we have one compose for each separately?
* What is the ultimate goal? To be sure nothing is been forgotten.


### Notes

* Checking the criteria for sprint 1.
* Checking the actual size of the issues with respect to the estimated size. 
* Candidate tag should be created before the release tag can be created during the meeting.
* Create events in Discord to make the team more productive.
* Create channel for brain storming.
* Create pull request before feature board is done.


#### Updating the user stories:

* [Create Home page - Basic:](https://github.com/amosproj/amos2022ws03-software-oscilloscope/issues/23)
* * The issue is assigned to Leander.

* [Create On/off button:](https://github.com/amosproj/amos2022ws03-software-oscilloscope/issues/26)
* * The issue is assigned to Nicolas.

* [Receive Signal:](https://github.com/amosproj/amos2022ws03-software-oscilloscope/issues/24)
* * The issue is assigned to Jan and Philipp.

* [Display cartesian plot:](https://github.com/amosproj/amos2022ws03-software-oscilloscope/issues/30)
* * The issue is assigned to Jens.

* [Create UI for Zoom feature:](https://github.com/amosproj/amos2022ws03-software-oscilloscope/issues/32)
* * The issue is assigned to Ingrid.

## Team Meeting (26.10.22)

### Participants
Team + Wieland Eckert
### Team members joined the meeting
  * Robert Balink (SM)
  * Dev Darshan Kasthuri Umashankar (PO)
  * Saber Jelodari (PO)
  * Jens Wächtler (SD)
  * Leander Tolksdorf (SD)
  * Leon Jünemann (SD)
  * Nicolas Kolbenschlag (SD)
  * Ingrid Münch (SD)
  * Marcel Schöckel (SD)


### Questions

* What does "Trigger on which channel, trigger levels, hysteresis" (from the project pdf) mean?
* Who is the release manager? 
* Do we have just two components or three? With respect to the generator.
* Clarification about the generator?

### Notes

* Discussion of release manager responsibility. 
* Finalizing T-shirt design.
* Sharing ideas and opinions on “STARFISH RATIO”, to make our team more efficient.

#### Updating the user stories:

* [Create “Hello world” generator:](https://github.com/dev3225/AMOS_shared_-featureboard/issues/8)
* * Poker planning for the issue, done by all the developers in the meeting.
* * The issue is assigned to Leon and Nicolas, and Jens is the tester

* [Docker setup:](https://github.com/dev3225/AMOS_shared_-featureboard/issues/6)
* * Poker planning for the issue, done by all the developers in the meeting.
* * The issue is assigned to Marcel and Leander and Jan, and Jens is the tester.

* [Create a "Hello World" page for front end generator:](https://github.com/dev3225/AMOS_shared_-featureboard/issues/7)
* * Poker planning for the issue, done by all the developers in the meeting.
* * The issue is assigned to Ingrid and Philipp and Jens.


## Dev Meeting (24.10.22)

Discussion of tech stack.

### Participants

* Jens Wächtler
* Leander Tolksdorf
* Leon Jünemann
* Nicolas Kolbenschlag
* Philipp Kramer

### Notes

We discussed a tech stack which in our opinion suits the requirements:

* Generator
  * Rust
    * High Performance
    * Good testability
  * (any framework?)
  * If the entry hurdle is too high, maybe switch to Java
* Frontend
  * JS + WebGL (framework)
  * Cypress for end-to-end tests
  * Maybe encapsulated by a high-level framework (React, Vue, Swelte)
  * Maybe compiled to WASM for performance
* Docker

Teams:

* Generator
  * Jens Wächtler
  * Nicolas Kolbenschlag
  * Leon Jünemann
* Frontend
  * Leander Tolksdorf
  * Philipp Kramer
  * Marcel Schöckel
  * Ingrid Münch
* Docker
  * Leander Tolksdorf
  * Marcel Schöckel

### Next steps

* Create a basic docker setup
* Create hello world generator
* Create hello world frontend


## Team Meeting (19.10.22)

### Participants
Team + Wieland Eckert

### Notes

* Decided on name: SOSCI. Logo as homework
* Filled out [Team contract](https://docs.google.com/spreadsheets/d/1LkogNOxEB1PuvZ_dC5O8McdhaW-5qJqzxbA99DIglhw/edit#gid=691985615)
* Decision about rotating team meeting moderator postponed due to required input friom Mr. Riehle
* Team members should proactivly engage in issue assignments.
  The skill matrix will be used for identifiying issue assignments, but the team agreed that everybody can take up an issue on interest
* Standup mails will be sent flexibel and individually
* The team agreed on notifiying the each other in case of issues of any kind
* Scope of sprint:
  * Team Contract
  * Team Logo
  * GitHub projects (Feature & Impediment) boards
  * Team T-Shirt


## Initial Meeting (19.10.22)
### Participants
* Wieland Eckert (Siemens Healthineers)
* Leander Tolksdorf (FU Berlin)
* Saber Jelodari (FAU Erlangen)
* Nicolas Kolbenschlag (FAU Erlangen)
* Marcel Schöckel (FAU Erlangen)
* Dev Darshan Kasthuri Umashankar (FAU)

### Notes

#### Project introduction

Requirements:
* 10 Channels input
* Independent Y position control
* Sweep speed controllable on the frontend (cm/s)
* Grid (x: time, y: amplitude)
* ...


#### Questions
* Are there any tech stack requirements, e.g. a specific language?
  * Browser: HTML and WebGL for the drawing
* Should main container and frontend be one docker container?
  * Start with what's easier. In the beginning one container is enough.
* Requirements ragarding CI/CD?
  * No special requirements besides the AMOS requirements
* Which format do messages have? Need complete specification of input data.
  * There is no specification (but maybe some os specification)
* Does the generator generate randomly or does it have to have user input?
  * Just create data and send it to the main container.
  * Maybe later some parameters and ui could be nice.
* Frontend requirements:
  * Vertical positioning should be implemented
  * Time sweep adaption via frontend
  * Continuously overwriting on previous data by timestep (Do not erase complete data on new cycle!)
