## Project Description

See the [Project Description Page](https://github.com/OneBusAway/onebusaway-application-modules/wiki/Google-Summer-of-Code-2017)

## Timeline
| Week | Period        | Activity           | Status  |
| ---- | ------------- |:------------- | ----- |
|      | Community bonding 	| Setup development environment for OpenTripPlanner and OneBusAway. | DONE |
| 1    | MAY 30 - JUNE 2	| Integrate Portland (rack-based bike rental system)  and Tampa (floating bike-based rental system) GBFS feeds into OTP | DONE |
| 2    | JUNE 5 - 9   	| Review and publish GBFS documentation for OTP	| DONE |
| 3    | JUNE 12 - 16	  	| Implement a default layer for floating bikes and zones/racks in OBA Android | DONE |
| 4    | JUNE 17 - 23	  	| Implement a default layer for floating bikes and zones/racks in OBA Android | |
| 5    | JUNE 24 - 30	  	| Implement a default layer for floating bikes and zones/racks in OBA Android | |
|      | First evaluation  	| | |
| 6    | JULY 1 - 7	  	| Add bikeshare as a mode in trip planning for OBA Android | |
| 7    | JULY 8 - 14	  	| Add bikeshare as a mode in trip planning for OBA Android | |
| 8    | JULY 15 - 21	  	| Add bikeshare as a mode in trip planning for OBA Android | |
| 9    | JULY 22 - 28	  	| Add bikeshare as a mode in trip planning for OBA Android | |
|      | Second evaluation	|  | |
| 10   | JUL 31 - AUGUST 4	| Support deep-linking to rent a specific bike  | |
| 11   | AUGUST 7 - 11	  	| Support deep-linking to rent a specific bike 	| |
| 12   | AUGUST 14 - 18	| Support deep-linking to rent a specific bike 	| |
| 13   | AUGUST 21 - 29	| Support deep-linking to rent a specific bike 	| |
|      | Final evaluation 	|  | |

## Meetings
| Date      | Record           | Status |
| --------- | ---------------- | ----- |
| MAY 10    | Mentors and student introduction. <br> Project briefing. | DONE |
| MAY 25    | Student setup OTP  dev environment. <br> Next steps: Integrate GBFS feeds in OTP, setup OBA deve enrionment.| DONE |
| JUNE 8    |  | CANCELLED |
| JUNE 22   |  | |
| JULY 6    |  | |
| JULY 20   |  | |
| AUGUST 3  |  | |
| AUGUST 17 |  | |
| AUGUST 31 |  | |

## Weekly Reports

### Week 1 (May 30 - Jun 4)

**1. What do I have completed this week?**

* Set up OpenTripPlanner GBFS branch with two different systems from the GBFS directory: 
    * A floating bike-based rental system (USF Share-A-Bull in Tampa, FL) 
    * A rack-based bike rental system (BIKETOWN in Portland, OR)
* Updated OTP (OpenTripPlanner) documentation about GBFS
* Investigated if OTP bike rental API endpoint supports a bounding box as a parameter and found that it is already implemented.
* Requested and received access to TriMet's Mod Slack project to interact with the responsible for the implementation of GBFS in OTP in order to update the bike rental API endpoint
* Studied how the map view is implemented in OBA (OneBusAway)
* Started to implement the next task: Implement a default layer for floating bikes and zones/racks in OBA Android

**2. What am I going to achieve for next week?**
* Finish implementing a default layer for floating bikes and zones/racks in OBA Android
* Update OTP bike rental API endpoint parameters documentation
* Study the differences in implementation of the Google and Amazon OBA map view (seems that there are differences)
* Create a Docker Image of OTP with the configured GBFS feeds 

**3. Is there any blocking issue?**
* Pull request to update documentation in the OTP repository failed because of [issue 2441](https://github.com/opentripplanner/OpenTripPlanner/pull/2441). I will have to understand how to solve the issue on the gbfs branch.

### Week 2 (June 5 - June 11)
**1. What do I have completed this week?**
* Partially implemented floating bikes and zones/racks in OBA Android in the default layer
    * Stations/Bikes are displayed as the default Google Maps marker
    * Requests to OTP are sent without a bounding box
* Reviewed the documentation for contributing to OBA
* I started the implementation in the master branch, after reviewing the contributing documentation I created a new branch for the work.

**2. What am I going to achieve for next week?**
* Finish implementing display of bikes and bike stations in the default OBA layer, including the right UI presentation for bikes and bike stations, show details about a station when it is clicked (such as number of free spaces, number of bikes, etc), include bikes in a separate layer to allow users to switch on/off bikes on the map, and make requests to OTP including the currently displayed map.
* Update OTP bike rental API endpoint parameters documentation
* Study the differences in implementation of the Google and Amazon OBA map view (seems that there are differences)
* Create a Docker Image of OTP with the configured GBFS feeds 

**3. Is there any blocking issue?**

There are no blocking issues, but including the bikes and stations in the default layer in OBA took longer than expected for various reasons: 
* I had to study how the Google Maps API work and how to add new markers to it
* I had to understand how the map overlays, controllers and other details in OBA are implemented
* I found issues with the communication from OBA with OTP when testing the Android app using a physical device. The problem is that my machine is not allowing connections from other devices (it is a Linux system and I am not familiar with how to change network configurations on it).After some investigation, I started using an Android emulator for the tests as it was taking too much time. I still have to allow connections from the physical device to speed up my tests.

### Week 3 (June 12 - June 18)
**1. What do I have completed this week?**
* Finished adding the bikeshare display on the main map of OBA.
* Solved problem (with the help pf Sheldon A. Brown) with my development environment that did now allow my physical Android device to reach the OTP server on my laptop
* Learned how to work with Docker
* Created a Docker image of OTP with two GBFS feeds: 
    * USF Share-A-Bull in Tampa, FL
    * BIKETOWN in Portland, OR

**2. What am I going to achieve for next week?**
* Improve the bikeshare UI on the main map
* Start working on the next task:
    *Add bikeshare as a mode in trip planning for OBA Android
* Update OTP bike rental API endpoint parameters documentation

**3. Is there any blocking issue?**

There are no issues at the moment.