Version 5.0

| Ver | Date | Who | Change |
|-----|------|-----|--------|
| 1.01 | 1/31/23 | Hunter | Added External Interface Requirements |
| 1.02 | 2/1/23 | Lachlan | Added Functional Requirements |
| 1.03 | 2/1/23 | Richie | Added Introduction |
| 1.04 | 2/1/23 | Henry | Added Overall Description |
| 1.05 | 2/6/23 | Everyone | Added Nonfunctional Requirements |
| 2.0 | 2/21/23 | Everyone | Revised functional requirements, numbered features, added conventions |
| 2.1 | 2/23/23 | Lachlan  | Added Basic System Design Document |
| 3.0 | 3/06/23 | Richie  | Edited functional requirements |
| 3.1 | 3/06/23 | Richie  | Added Schedule |
| 4.0 | 4/19/23 | Hunter | Revising SDS |
| 5.0 | 5/31/23 | Hunter | Revising SDS |
| 6.0 | 10/12/23 | Henry | Revising SDS to reflect new requirements for Fall 2023 |

[[_TOC_]]

https://gitlab.cs.wwu.edu/202310-crew/crew/-/wikis/Software-Requirements-Specification

# Introduction

## Purpose

_This document contains the requirements for the CrewsOutThere Service, created for the Civil Air Patrol (CAP), along with the agency’s members. This document will describe the product’s features, functional and non-functional requirements, and scope with enough detail to complete the project. The project will implement an SMS text-messaging based app, that enables CAP members to easily set up flights and respond to requests for crew members._

## Document Conventions

_List of Abbreviations:_

_COT - CrewsOutThere (The name of the service)_

_SMS - short message service_ 

_CAP - Civil Air Patrol_ 

_FR - Functional Requirement_ 

_MIT - Massachusetts Institute of Technology_

## Intended Audience and Reading Suggestions

_This document is intended for the developers of CrewFinder products, their project manager, and the client leading the project._

## Project Scope

_The project will allow users to add and remove themselves from a messaging list, based on their role in CAP and their location. Additionally, they can check what lists they are currently on. Users can also request a crew or respond to a crew request, in which the responses are first come first serve. This project is meant to be an SMS text-messaging based service, so there will be no mobile application or web UI._

## References

More information on the civil air patrol in Bellingham: https://bellingham.cap.gov/ 

Use Cases Document: https://docs.google.com/document/d/1A7_hcPEZ7ZpeqQVN8rJ1VSpGbLKLp4x23oo00Cbd5Qg/edit?usp=sharing 

Test Cases Document: https://docs.google.com/spreadsheets/d/1-Tv2Rbyvl60BLy6yJ2-KHlzrD-DEeAc3jukCG7Qyvgc/edit?usp=sharing 

Basic System Design Document: https://docs.google.com/document/d/1xqDM_J-fDTaXgNx4quRCb4481GOCv3QrxXOchGkuwLI/edit?usp=sharing

Schedule Document: https://gitlab.cs.wwu.edu/202310-crew/crew/-/wikis/uploads/2763fe77bfe955f9937ff4792e855670/Schedule_-_Sheet1.pdf

ER Diagram: https://docs.google.com/drawings/d/1GIvlp66GbSd37U7d7mw66B_dftimJGOzEE1OjvTAJQQ/edit

MIT License: https://mit-license.org/

# Overall Description

_The Overall Description provides an overview of CrewsOutThere (COT), its features, as well as how it fits into CAP._

## Product Perspective

_CAP’s current scheduling algorithm is not efficient in scheduling quick notice flights. COT is intended to be used alongside CAP’s current scheduling software. It is not intended to replace their current scheduling application for missions. If a member of CAP wanted to schedule a flight quickly, they would use COT to assemble a crew to then launch the mission using their current software._

## Product Features

_COT will allow the user to opt-in to flights via text messaging. The system will notify the user if a flight becomes available. The user can then decide if they wish to be added to said flight. The user will specify what roles in the crew they can occupy. So, the user will only be notified if their role is needed. COT will also allow the user to start a flight and request specific crew members._

## User Classes and Characteristics

_There are two generic user classes: cadets and non-cadets. These two groups are distinct in how they are notified by the system about flights. Cadets will not schedule flights but can be added to flights. Cadets do not fill a role that is required for a crew to fly, so they will be notified if a crew has open passenger positions. Furthermore, a cadet's parent is texted any text message sent to their cadet and the parent is able to respond for the cadet. Non-cadets are any other members of CAP. These users can start a flight crew or be added to an existing flight crew. These members have a role they can fill, they will be notified if their role is requested or if there are open passenger positions._

## Operating Environment

_The user’s entire interaction with the system will be through text messaging, any device that can send SMS messages will be compatible with COT. Requests and response will be handled by a web server hosted by a NetBSD machine._

## Design and Implementation Constraints

_The implementation of COT will be entirely through SMS messages. No other external systems that users can directly interact with will be used._

## Assumptions and Dependencies

_COT will use a system that allows a computer to send and receive SMS messages._

# Functional Requirements

_FR1: The system shall receive texts from users._

_FR2: The system shall send texts to users._

_FR3: The system shall send acknowledgement messages to users._

_FR4: The system shall handle bad user input._

_FR5: The system shall parse messages given by users._

_FR6: The system shall interact with and modify the database._

_FR7: The system shall present results of the database queries to users._

# Features

_This section covers the major use cases of COT. Each feature is dependent on some or all of the functional requirements listed above, listed at the end of each feature's section. A link to use case diagrams for features is in the reference section._

## 1 Users will be able to add themselves to a messaging list

### 1.1 Description

_A user will be able to send a message to the system specifying what messaging lists they would like to be added to and their name and phone number will be put on that list._

### 1.2 Priority

_High level priority, required for basic functionality._

### 1.3 Stimulus and Response

_A user sends an SMS message to the system detailing their name as well as the names of the lists they would like to be added to. The system will then add their name and phone numbers to the specified lists and then will send a confirmation response text to the user._

### 1.4 Functional Requirements

_FR 1, 2, 3, 4, 5, 6_

## 2 Users will be able to remove themselves from lists that they exist on

### 2.1 Description

_A user should be able to send a message to the system specifying what messaging lists they would like to be removed from and their entries in the specified lists will be removed._

### 2.2 Priority

_High level priority, required for basic functionality._

### 2.3 Stimulus and Response

_A user sends an SMS message to the system detailing what lists they would like to remove themselves from. Then, the system will remove their name and phone number from the specified lists and return a confirmation message to the user._

### 2.4 Functional Requirements

_FR 1, 2, 3, 4, 5, 6_

## 3 Users will be able to check what messaging lists they are on.

### 3.1 Description
https://docs.google.com/document/d/1xqDM_J-fDTaXgNx4quRCb4481GOCv3QrxXOchGkuwLI/edit?usp=sharing
_A user should be able to send a message to the system requesting information on what messaging lists they are on and the system should respond with the names of the lists that their contact entry appears on._

### 3.2 Priority

_High level priority, required for basic functionality._

### 3.3 Stimulus and Response

_A user sends an SMS message to the system requesting to know what lists they are on. Then, the system will check every list to see if their contact information exists, and the system will respond with a message containing the name of every list that their contact information appeared on._

### 3.4 Functional Requirements

_FR 1, 2, 3, 4, 5, 6, 7_

## 4 Users will be able to message the system saying they need to fly and need crew members.

### 4.1 Description

_A user should be able to message the system saying that they need crew members to fly. The system should then message users on the applicable lists relaying the request to fly message. Then if the mass message receives responses, the system should relay the contact information of the first response to the original sender._

### 4.2 Priority

_High priority, required for basic functionality._

### 4.3 Stimulus and Response

_A user will send a message to the system saying that they need to fly and that they need a crew. The system should then respond with a confirmation stating that it received the request. Then the system should relay the request to all members on the applicable lists. Then when the first user responds to the request, their contact information should be relayed to the original sender._

### 4.4 Functional Requirements

_FR 1, 2, 3, 4, 5, 6_

## 5 When a user requests a crew for flying, they can specify what roles they need and which airport they will be flying out of

### 5.1 Description

_When a user requests a crew to fly with, they should be able to specify what crew roles they need as well as what airport they plan on flying from. Based on these specifications the system will relay the message to users based on the specified criteria._

### 5.2 Priority

_Medium-high priority, not required for basic functionality, but necessary for a useful product._

### 5.3 Stimulus and Response

_When a user sends a request-for-crew message to the system, they will specify what roles they need as well as what airport they will fly out of. The system will then be able to extract the specified parameters and query the database for all users that match the parameters. Then, the system will relay the request-for-crew message to the relevant users._

### 5.4 Functional Requirements

_FR 4, 5_

# External Interface Requirements

## User Interfaces

_The COT system will only work through SMS texting. Users will interface with the system via texting key phrases to our phone number and our system will respond appropriately, by relaying the message to the correct people based on the lists they are on or sending a confirmation message back to the original user._

## Hardware Interfaces

_The system will be hosted on a NetBSD machine. The users will interface with the system with their cellular devices. Other than these, there are no hardware interfaces for this system._

## Software Interfaces

_We will be using a NetBSD web server to host the system and will interact with that via golang. We will be using MySQL to interface with our database that will store all of the user’s information._

## Communications Interfaces

_We will be using Flowroute for the SMS messaging system that will allow users to communicate with our system and each other._

# Other Nonfunctional Requirements

## Performance Requirements

_The system shall send confirmation messages within 7 seconds after a user sends a text._

## Safety Requirements

No known safety requirements at this time.

## Security Requirements

The system shall prevent SQL injection with user input validation and sanitization. The system shall allow only privileged users access to the database. The system shall protect the users' personal identifying information.

## Software Quality Attributes

_The system shall send a confirmation message on every message sent from the user and the system begins processing the message. The system shall send an error message on every message unable to be processed by the system that is sent from the user._

## Licensing

As per the MIT License: Permission is hereby granted, free of charge, to any person obtaining a copy of this software and associated documentation files (the “Software”), to deal in the Software without restriction, including without limitation the rights to use, copy, modify, merge, publish, distribute, sublicense, and/or sell copies of the Software, and to permit persons to whom the Software is furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED “AS IS”, WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE SOFTWARE.