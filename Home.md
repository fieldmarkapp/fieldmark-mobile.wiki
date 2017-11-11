# FieldMark

## Description of Minimal Viable Product (MVP)
FieldMark is a mobile / dashboard solution that makes it easy to collect, organize, and manage data from on-site field visits; the goal is to simplify an existing overly-complicated process to provide a more efficient workflow.

## Features include:
* Mobile + dashboard 
* Upload schematic drawings to the cloud
* “Drop a pin” on a schematic drawing to set a location
* Take photos and add comments at specified location
* Data syncs / autosave when changes are made

## User Stories (dashboard):
* As a user I can log in to the dashboard and access my current projects.
* As a user I can access details of a specific project.
* As a user I can view the information recorded from a site visit.
* As an admin I can add a new project, edit an existing project, and delete projects.
* As an admin I can a assign team members to projects.
* As a user I can upload a set of schematic drawings before going to the job site.

## User Stories (mobile)
* As a user I can log in to the app.
* As a user I can access the projects I've been assigned to.
* As a user I can mark a location on an uploaded schematic drawing to start taking field notes or pictures

## Delegation of tasks and responsibilities
* Dory: 
* Luke:
* Scott:
* Josh:

## Timeline
**Sprint 0**
* 10/1 - 10/7
* Complete project specifications 
* Create project repo and add members
* Create Slack Channel 
* Define scope
* Research
* Wireframe

**Sprint 1**
* Set up backend; server - database
* AWS implementation

**Sprint 2**

**Sprint 3**
* Bare bones; 80% functionality

**Sprint 4**
* 100% functionality; make it pretty; design icon
* DEPLOYMENT

## Tech List
* React Native for mobile
* React / Angular for dashboard
* AWS for cloud integration
* NodeJS 
* ExpressJS 
* PostgreSQL
* Auth0
* CSS or SCSS

## Specifications and Business Requirements
The purpose of ArchiTek is to simplify the process of documenting / recording notes while on-site, and to make managing / reviewing that data easy.

**Current problems:**
* Not efficient juggling handwritten notes / drawings, while using other equipment (tape measure, laser distance meters etc.), and taking pictures. Overall a very cumbersome process.
* The data collected is not well organized; time is wasted figuring out where each picture was taken, and sometimes notes don’t make sense, or are unreadable at second glance.
* In order to write a report, all the data has to be sifted through again, and needs to be manually pieced together before sharing with contractors/subcontracts/clients etc.
* Existing applications are clunky, not intuitive, missing features, or are geared towards contractors or for site audits, not necessarily for use in the early stages of design.
* Top of the line equipment, like 3D scanners, are out of budget for most people and businesses (~$16,000).

ArchiTek eliminates these unnecessary steps by maximizing time spent in the field (saving both time and money), while also making it easy to revisit / share the information that was documented.

**Wide target market, including:**
Architects, interior designers, engineers, general contractors, subcontractors, building inspectors, project managers, homeowners looking to renovate, and diy enthusiasts.

## Stretch Goals:
* Image annotations for both schematic drawings and photo images
* Export data as a site observation report to share with other members on the team
* Local storage
* Cross-platform
* Integration of AR for in-app measurement
* Export of dimensions to 2D / 3D software
* Integration with 3D scanners