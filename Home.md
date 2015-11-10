# Welcome to memberSys wiki
***

## Parts of the system
* Member register
  * Should only contain events concerning members
    * New user
    * ~~Password changed~~
    * Payment accepted
    * Membership date updated
    * Machine certified
    * Add more ...
  * Should be auditable, all changes signed and verified.
* Access database
  * Should contain all attributes about users access rights.
  * Machine certifications
  * Membership valid
  * Authentication
* Payment system
  * Integration with payment system, to add payments to user
  * Possible to link app to trigger payment app
* Interfaces (web/app/...)
  * User databases
    * User profiles with attributes the user fills in
    * Member information sourced from member register
    * Access information from ldap database
  * Roles
    * Public
    * User
      * Responsibilities
        * Treasurer
        * Machine x,y,z.
        * Add more ...
  * Information elements
    * How to become a member / signup - public
      * Facebook/Google/Github/Password possible signup possibilities
    * Current Makerspace events - public
    * Member events - current user only
    * User profile show/edit - current user only
    * List of members - public / members only / none (user option)
    * Book machine - current user
    * List machines schedule - public
    * List machine certification - current user only
    * Certify user to use machine - Machine responsible
    * Approve payment - Treasurer
    * Label maker interface - members only.
    * Add more ...

## Ideas for what technology to use.
* Proposal (first draft)
  * Register with event sourcing and cqrs, with mongodb or eventstore, and sourced-repo-mongo / sourced npm modules.
  * User database mongodb (could be same as db, or split)
  * User account login could use http://passportjs.org/, not tried it yet, but looks good.
  * Access database, some ldap implementation. ApacheDS looks interesting.
  * Interface could be implemented in nodejs with React, and React native for android/iphone apps
  * Use React relay for communication between client and server parts of interface.
  * Use Servicebus for interface between server part and event sourced backend
  * Backend made up of microservices that listens on commands, and writes new events into register, or trigger new events for other services like update ldap database.
  * http://slides.com/stefankutko/nodejs-microservices-event-sourcing-cqrs inspiration for this design.

## Random stuff that would be fun to try
* Eddybeacons/ibeacons in the makerspace to support location based information in the app - Walk up to the machine and get information about it, no need to lookup information about machine, automatic login and so on... Could also be used as indoor location tracking if you get lost. Or as indoor navigation for your awesome robot...
* NFC access at all machines, you need to tap a phone/badge or other NFC device to access the machine / could enroll any NFC capable device to be able to use it.