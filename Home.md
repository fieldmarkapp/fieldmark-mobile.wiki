[insert app name] 

Name suggestions:
* OnSite
* SiteVisit
* ArchToolbox
* ArchLogiQ
* ArchTECH
* ArchTEK

### Description of Minimal Viable Product (MVP)
[insert app name] is an easy to use mobile solution for on-site field visits.  This application makes information gathering easy and allows for efficient and simplified data collection with an intuitive user interface that produces high quality, visually appealing, site observation reports.

### Features include:
* Mobile platform
* Upload plans (CAD) to the “cloud” (not sure if this is possible, but can a plan be “pinned” to google maps so the user wouldn’t need to locate where they are on the drawing? The drawing would automatically reorient as the user is walking through the site (like a real map), using geolocation?)
* “Drop a pin” on the plan to set a location
* Take photos (option to add markup - dimensions, area of focus etc.), add comments, assign tasks (ex. assign a task to someone on the team, or who to follow up with for an issue), or take quick measurements (build floor plans? maybe option to export to AutoCAD or SketchUp?)
* Data syncs / autosave when changes are made
* Export data as a site observation report to share with other members on the team

### Stretch Goals:
* Cross-platform
* Integration with 3D scanners

### Delegation of task and responsibilities
* Dory: User experience, User Interface, Floater??
* Luke:
* Scott:
* Josh:

### Timeline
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
* Possibly Google Maps API
* Set up basic frontend - take photos, form fillable content
* Figure out how to add markup to images

**Sprint 2**
* Integrate AR feature?
* OAuth / login capability
* Exporting data as a PDF

**Sprint 3**
* Bare bones; 80% functionality

**Sprint 4**
* 100% functionality; make it pretty; design icon
* DEPLOYMENT
* Submit to App Store? (Not sure how long of a process this is, or if we will get to this point?)

### Tech List
* Swift and ARKit (Objective-C?) or React Native and ? for mobile (can react native support AR if we go in that direction?)
* AWS (for cloud integration)
* Google Maps API (maybe)
* NodeJS 
* ExpressJS 
* PostgreSQL
* OAuth
* bcrypt
* CSS or SCSS

### Specifications and Business Requirements
The purpose of [insert app name] is to simplify the process of documenting/recording notes while on-site.

**Current problems:**
* Not efficient juggling handwritten notes/drawings, while using other equipment (tape measure, laser distance meters etc.), and taking pictures. Overall a very cumbersome process.
* The data collected is not well organized; time is wasted figuring out where each picture was taken, and sometimes notes don’t make sense, or are unreadable at second glance.
* In order to write a report, all the data has to be sifted through again, and needs to be manually pieced together before sharing with contractors/subcontracts/clients etc.
* Existing applications are clunky, not intuitive, missing features, or are geared towards contractors or for site audits, not necessarily for use in the early stages of design.
* Top of the line equipment, like 3D scanners, are out of budget for most people and businesses (~$16,000).

**ArchToolbox eliminates these unnecessary steps by maximizing time spent in the field (saving both time and money), while also making it easy to revisit/share the information that was documented. **

**Wide target market, including:**
Architects, interior designers, engineers, general contractors, subcontractors, building inspectors, project managers, homeowners looking to renovate, and diy enthusiasts. 