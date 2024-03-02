Version 2.0

|Ver|Date|Who|Change|
|---|----|---|------|
| 1.0  | 1/17/23   | Henry, Hunter, Lachlan, Richie  |  Added background          |
| 1.01 | 1/20/23   |       Lachlan, Hunter           | Vision and Scope Revisions |
| 1.02 | 1/20/23   |            Richie               | Vision and Scope Revision  |
| 1.03 | 1/20/23   | Henry                           | Revised business requirements |
| 2.0  | 10/12/23  | Hunter                          | Added features which have been requested by CAP after testing |


[[_TOC_]]

# Business Requirements

##  Background

_The Civilian Air Patrol (CAP) was founded in 1941 as a partner of the United States Air Force. CAP's main three functions are providing aerial emergency services, aerospace education, and training cadets._

## Business Opportunity

_CrewsOutThere will be an easy way to get flights scheduled on short notice so members of CAP may make optimal
choices with their resources. Planes will be able to get into the air more often. Additionally, cadets
will be able to get their free flights before they turn 18 easier._

## Business Objectives and Success Criteria

_Increase in the number of flights flown by CAP with fuller planes and more cadets getting rides as well as completing their free orientation flights before they turn 18._

## Customer and Market Needs

_People living inside the US want a well qualified CAP program as they perform essential services at a significantly reduced price compared to what it would cost for the Air Force to perform the same duties that CAP does. Our system will make it easier to organize flight crews that can help to accomplish these goals._

## Business Risks

_There are none at this time._

# Vision of the Solution

## Vision Statement

For CAP pilots who need to identify potential passengers, CrewsOutThere is a text-messaging
based solution. Unlike calling around people's phone numbers, our system will identify users
with certain needs and abilities.

## Major Features

_Major features include: 
Users adding themselves to a messaging list. Users removing themselves from a messaging list. Users checking what lists they are on. Users texting the system saying they want people to fly with and applicable users will have the message relayed to them. Responses to messaging list SMS being relayed to original messenger in a first come first served manner. Requests will be given five minutes before they time out. Messages being sent over SMS. Messengers can be filtered by airport._

## Assumptions and Dependencies

_CrewOutThere will rely on a server that is able to send and receive text messages._

# Scope and Limitations
## Scope of Initial Release
_Through SMS text messages, users can:_

- _add themselves to a messaging list as a certain role or airport_
- _remove themselves from a messaging list_
- _Check what lists the user is on_
- _Request for a crew_
- _Respond to a crew request (requests are first come first serve)_

_Additionally, there will be Command line integration, where an administrator may add, remove, and update information about the available roles and airports, as well as remove certain users and those invited by certain users_

## Scope of Subsequent Releases
- _New command line integration for including additional information about roles or airports, as well as the ability to invite someone to the system via the command line_
- _Users can add themselves to multiple airport or role lists in one single text message_
- _Linking of parent and child relationships within the system for cadets to ensure parents are aware of all interactions their cadet child (or children) are involved in, and can respond to requests for them_
- _Integration of regions, allowing requests to be broadened to anyone within a certain region, rather than specific airports_
- _Implementation of events, where users can be registered at a specific event for a period of time, and can be notified if there is an important issue at the event_

## Limitations and Exclusions
_No Limitations at this time._

_Exclusions include:_
- _The system will not include a website to interface with._
- _The system will not verify the credentials or qualifications of users._

# Business Context

## Stakeholder Profiles

_Stakeholders are: Cadets working with CAP so that they can more easily complete all of their free orientation flights. CAP as an agency as they benefit from more flights as they will have more experienced crews._

## Project Priorities

_Prioritize the major features identified above based on the relative
return-on-investment._

## Operating Environment

_CrewOutThere will be interacted with on a user's phone, specifically with SMS messaging._