
|Ver|Date|Who|Change|
|---|----|---|------|
| 1.0  | 10/19/23   | Henry, Hunter, Lachlan, Richie  |  Roles and Airports |
| 1.1  | 11/02/23   | Henry, Hunter, Lachlan, Richie  |  FlowRoute Integration |
| 1.2  | 11/06/23   | Lachlan                         |  Sending SMS for Integration |

[[_TOC_]]

# Multiple Roles and Airports
## CoT
### Adding Multiple Roles or Airports
In COT’s current state, if a user wanted to add themselves to the MO and PAX role, they would need to type these 2 messages:

`I want to be an MO`

`I want to be a PAX`


Our goal is to allow a user to declare themself as an MO and a PAX in one message. For example:

`I want to be an MO PAX`


However if the user decided to say a role that didn’t exist we would need to have different response types

For example, if someone said 

`I want to be a XX YY`

We would need to respond with something like (These don’t need to be exact)
“None of the roles provided exist in our system”


But if a user as some correct roles and some incorrect, for example:

`I want to be a XX MO YY PAX`

We will respond with something like:

`Roles Added: MO PAX`

`Couldn’t add Roles: XX YY`

And then add MO and PAX as their roles in the database


## CrewCLI
### Assign Roles or Airports to Users
Add the -u flag to the command line tool, allowing the admin to add or remove a user's roles and airports.

Note: Enforce 11-digit phone numbers. Must be prepended with a country code.

`./crewCLI -u phone_number [type] [option] code`

#### Required arguments
phone_number: Phone number associated with a user in the database.

code: The code of the airport or role being used (ex: KBLI or MO).

#### Options
-i: insert, adds the specified code to the user.

-d: delete, deletes the specified code from the user.

#### Type
-a: airport, specifies that the current command is using an airport code.

-r: role, specifies that the current command is using a role code.

# Flowroute Migration Requirements

## A)
Change our ListenAndServe flow

### A.1)
In crewDriver.go, before calling listenAndServe, create a goroutine, this will be out "text sender"

### A.2)
In listenAndServe routines spawned: Validate the text, create the response message JSON blob (D), put the response in the queue and Semaphore Up (See (B)). Don't try to send the message directly

### A.3)
The "text sender" listens to the priority queue table and will try to send a message. Lower value timestamps should be prioritized

#### A.3.1)
Sender works with a Semaphore, value should be -1 and is asleep when nothing is in the table

#### A.3.2)
When sem > -1 continuously loop, trying to send SMS from the queue until the queue is empty and sem == -1. See (B) for this process

##### A.3.2.1)
In the loop, do individual query for an item to send at each iteration of the loop. This allows the timestamp priority system to work


## B) 
Queuing system for sent SMS

### B.1)
Requires new table in the database, this act as a priority queue with the priority being the lowest timestamp. Additionally, a Semaphore is required to avoid race conditions for insertion.

#### B.1.1)
Every sent SMS will have its JSON blob (D) and timestamp placed in the table. This is done post validation of the text and a with the outgoing text created

##### B.1.1.1)
If SMS is for a flight request, assign it a proper timestamp like what we do when receiving a text.

##### B.1.1.2)
If SMS is for any other request, assign it a timestamp of 0

#### B.1.2)
Upon sending an SMS and receiving an http response 200 (success), remove the entry from the Database queue. Semaphore Down

#### B.1.3)
Upon sending an SMS and receiving an http response 429 (rate-limit-exceeded), decrement timestamp in the DB. Semaphore should stay the same

### B.2)
Right now the queue is a DB table, in the future if continuously querying the DB becomes problematic, we suggest changing the table to a file in the VM (or crewsControl) that can be used for the queue

## C)
Parse incoming SMS messages

### C.1)
Extract the phone number of the sender from received data. We are receiving on FlowRoute V2.1

### C.2)
Extract the body of the message

### C.3)
Create the timestamp for time received, this should already exist in the httpServe title

### C.4)
Extraction of fields from received data should ot rely on hard-coded positions. Extract based on field names

### C.5)
Assign these values to variables that get passed into our commandParser. The parsing of inbound FlowRoute SMS should function identically to existing inbound SMS parsing for Twilio

## D)
Make JSON blobs for outbound SMS

### D.1)
Create nested structs to simulate JSON

#### D.1.1) 
Refer to the v2.2 documentation for required fields in the body of the JSON https://developer.flowroute.com/api/messages/v2.2/send-an-sms/

#### D.1.2)
The API requires the account access key and secret key. These must be part of the headers section of the JSON sent to the API in order to correctly authorize and send the SMS.

##### D.1.2.1)
The access and secret keys must be retrieved from the cot.conf file. Refer to existing code in the Encryption

### D.2)
Send to https://api.flowroute.com/v2.2/messages

### D.3)
http response 202 is a success. If it's not 202, something went horribly wrong and the system will blow up

### D.4)
Note: Yes, we are sending messages on v2.2 and receiving them on V2.1, this is not a typo

## E)
Reformat messaging to comply with FlowRoute requirements

### E.1)
Edit the START/Opt-in message. This is the message that is first sent to a user when they are invited to CrewsOutThere. Refer to the appropriate field in the FlowRoute Campaign Application Doc.

## F)
Handle users opting out

### F.1)
If a user messages the system saying STOP, they are to be removed from the database. When the user messages the system stop, we do in fact receive this. We also receive the SMS when a user messages start.


