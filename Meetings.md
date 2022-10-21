A place for meeting documentation.

# Recurring meetings
* Wed, 12:15-13:45: Team Meeting
* Dailies?

# Meeting documentation

## Initial Meeting (19.10.22)
### Participants
* Wieland Eckert (Siemens Healthineers)
* Leander Tolksdorf (FU Berlin)
* Saber Jelodari (FAU Erlangen)
* Nicolas Kolbenschlag (FAU Erlangen)
* Marcel Schöckel (FAU Erlangen)
* ...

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

## Team Meeting (26.10.22)

### Participants
Team + Wieland Eckert

### Questions

* What does "Trigger on which channel, trigger levels, hysteresis" (from the project pdf) mean?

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