# General

## Database

This section contains an explanation of the database including its structure. Starting off, each table will be described. Their attributes, their relations to one another, and what they represent will be examined. The database is used to keep track of members, their status in the system, the members attributes, airports, and flight requests.

### Members

The Members table has six attributes: 'phone_number', 'name', 'added_by', 'notify', 'is_valid', and 'timestamp'. This table represents all active members of CrewsOutThere and is the basis for most of the operations performed by the system. 'phone_number' is an 11 character long string and is the primary key. A user's phone number is what is used to uniquely identify them and is used across many other tables. 'name' is a nullable 30 character long string that is the member's full name, or whatever name they choose to give. The only time this is used is when responding to flight requests and it is only given to the person who made the initial request. 'added_by' is an 11 character long string that is another phone number. This phone number is the phone number of another member who added the corresponding member to the system. CrewsOutThere uses a grandfathering invite scheme to add users, so the system can trace back who added whom. 'notify' is an integer that is either set to 1 or 0. This integer tells the system if the user has notifications turned on or off. If set to 0, the user will not be notified to any flight requests. 'is_valid' is a nullable integer that is either set to 1 or 0. This attribute is used when inviting another user. When first inviting a new user, said user is immediately added to the system with their phone number and the is_valid bit set to 0 by default. While is_valid is not set, the user cannot fly, add themselves to roles, or add themselves to airports. Only after they have given their name and confirmed, is_valid will be set to 1 and the user can interact with the whole system. timestamp is an 8 byte integer that stores the time the user was invited to the system. This number is used to see if an invited member has accepted their invite. If they have not and it has been five minutes since they were invited, the user will be removed from the system. This is to prevent clutter in the Members table.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| phone_number | varchar(11) | NO | PRI | NULL |
| name | varchar(30) | YES |  | NULL |
| added_by | varchar(30) | NO |  | NULL |
| notify | int | NO |  | NULL |
| is_valid | int | YES |  | 0 |
| timestamp | bigint | YES |  | NULL |

### Airports

The Airports table has two attributes: 'iata_code' and 'comment'. This table represents a list of available airports a user can choose to fly out of. 'iata_code' is a 4 letter string that identifies the airport (ex: KBLI represents the Bellingham International Airport). 'comment' is a nullable string that contains any extra information about the airport. This comment can be used to give the full name of the airport, for example. This table stays relatively static, with airports being added or removed only by the database administrator. Once an airport has been added, any member of CrewsOutThere can add themselves to said airport to receive notifications from it.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| iata_code | varchar(4) | NO | PRI | NULL |
| comment | varchar(255) | YES |  | NULL |

### Flies

The Flies table has two attributes: 'phone_number' and 'iata_code'. The Flies table comes from the relationship between the Members table and the Airports table. 'phone_number' is an 11 character long string that is the phone number of a member of CrewsOutThere. 'iata_code' is a 4 character long string that exists in the Airports table. Each row shows what members fly at which airports. For example, the row with attributes '11234567890' and 'KBLI' means that the member with the phone number 11234567890 can fly at KBLI (the Bellingham International Airport).

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| phone_number | varchar(11) | NO | MUL | NULL |
| iata_code | varchar(4) | NO | MUL | NULL |

### Roles

The Roles table has two attributes: 'role_name' and 'description'. Each entry within the table is an available role that a member can sing up as. 'role_name' is a 10 character long string that is an abbreviation of the role's name. For example, an available role is 'Aerial Photographer', so there is an entry with 'AP' as its name. 'description' is a nullable 50 character long string that describes or gives the full name of a role. Roles remains relatively static, where each role can only be added or removed by the database administrator.

| Field | Type | NULL | Key | Default |
|-------|------|------|-----|---------|
| role_name | varchar(10) | NO | PRI | NULL |
| description | text | YES |  | NULL |

### Wants

The Wants table has two attributes: 'phone_number' and 'role_name'. The Wants table comes from the relationship between the Members table and the Roles table. Each entry in the Wants table represents a role that a member has assigned themself as. 'phone_number' is an 11 character long string that is the member's phone number. 'role_name' is a 10 character long string that is the role belonging to a corresponding member. As an example, the row with '11234567890' and 'MP' means that the member with the phone number 11234567890 is a Mission Pilot. Each member can have multiple entries in this table if they have assigned themselves multiple roles.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| phone_number | varchar(11) | NO | MUL | NULL |
| role_name | varchar(10) | NO | MUL | NULL |

### Requester

The Requester table has three attributes: 'phone_number', 'timestamp', and 'request_message'. Each entry within the table represents an ongoing flight request. 'phone_number' is an 11 character long string that is the requester's phone number, taken from the Members table. 'timestamp' is an 8 byte long integer and is the primary key of the table. 'timestamp' shows the time that the request was made. 'request_message' is a text type string that is the requester's message to the system.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| timestamp | bigint | NO | PRI | NULL |
| phone_number | varchar(11) | NO | MUL | NULL |
| request_message | text | NO |  | NULL |

### Contacts

The Contacts table has three attributes: 'requester_phone', 'contacted_phone', and 'timestamp'. This table represents all ongoing flight requests and who has been contacted. 'requester_phone' is an 11 character long string that is the phone number of the member who sent out the request. 'contacted_phone' is an 11 character long string that is the phone number of the member who received the request. 'timestamp' is an 8-byte integer that represents the time that the request was sent. Every row within the table is a member that has received a request from another user, the request is assumed to be ongoing and the timestamp is used to remove any requests that have been in the system for too long.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| requester_phone | varchar(11) | NO |  | NULL |
| contacted_phone | varchar(11) | NO | PRI | NULL |
| timestamp | bigint | NO |  | NULL |

### Deferred

The Deferred table is extremely similar to Contacts and has the same attributes as Contacts with one additional attribute: 'request_message'. request_message is a string that has the original request message sent from a member in it. Each row in the deferred table represents a request that has not been sent to a user because said user is in the middle of answering a different request. An example of when this table would be used is if a member has assigned themselves for two different roles in the same airport and both those roles are requested for a flight. Said member would receive a notification for the request, then the system will pull the first request for that number from Deferred and send another notification.

| Field | Type | Null | Key | Default |
|-------|------|------|-----|---------|
| requester_phone | varchar(11) | NO | PRI | NULL |
| contacted_phone | varchar(11) | NO | PRI | NULL |
| request_message | text | NO |  | NULL |
| timestamp | bigint | NO | PRI | NULL |

## Encryption Folder

# Server

## Twilio

This section explains how we connect to Twilio and how we use it to send messages to users.

### TwilioConnect.go

In order to use Twilio throughout crewsOutThere and other programs we need to create a Twilio Rest client which is what we do in TwilioConnect. We retrieve our SID and Auth_Token which is required to authenticate our account with twilio. Once we have done this we can create our Rest client through the two twilio-go packages. Then whenever we want to send a message throughout our programs we just refer to this Rest client.

### CrewDriver.go

We also use Twilio to receive our inbound SMS messages. This is where our Http Server comes in, but first it must be set up. In CrewDriver.go we register two functions with the http.HandleFunc calls. What these do is whenever we catch an Http post on the extension specified in the first argument to HandleFunc, we will pass the received Http post to the function defined in the second argument. Then, after we register our functions we make a call to http.ListenAndServe on port 3000. This is important because port 3000 is the default port Twilio sends messages to and is also defined on the Twilio website by the product owner in their Twilio account information. It is also important to know that ListenAndServe is a blocking function that will wait to receive the Http Post. Then, when it does receive a post it will create a goroutine that then is redirected to the handler with the post and we enter the main flow of crewsOutThere. Be careful with this because certain things with the go/mysql library do not explicitly support concurrency so it is possible to get into trouble when receiving Http posts too close together.

### HttpServ.go

HttpServ is fairly straightforward. ReceiveText will intake the Http post and then parse it for the fields that crewsOutThere cares about, being the phone number that sent the message, and the message itself. However, as of writing, Twilio sends us all fields of the Http post concatenated together in the form of FieldName=FieldValue, and then each Field is &'ed together. So we must call parsePost to extract the fields we want from the body of the Http post. Then when we are done parsing the Http post we create a timestamp for bookkeeping purposes and pass this data into the state machine section of crewsOutThere.

## Commands

This section explains the pipeline of commands, including setup and processing. **ALL** of the relevant code is in the `crewsOutThere/command/` directory.

Command parsing is done using Regex. [Regex101](https://regex101.com/) is a useful tool for creating new regexes for Go. Be sure to select Golang on the left to get the syntax.

### ParserSetup.go

Parsing starts in the `parserSetup.go` file. The whole point of this file is to create all of the regex that will be used for commands. This file has some arrays of strings, the `wantStarters` array contains what words are expected when the user says "I want to". For example, one of the commands is `I want to be an MO`, so `be` would be a `wantStarter`. We also have some other arrays like `dont` and `from`, which simply contains synonyms of the words "don't" and "from" respectively.

### commandParser.go

This is the file that will use the regexes to parse incoming text messages. `ValidateAndParse` will be the main entry into this file from twlio. `parse` will use the regex and return a string to send back to the user.

### commandFly.go

Requesting to fly is the most complicated command in this service, and has its own dedicated file. This file manages flight requests, including handling requests, responding to the right people, queuing requests, timing out requests, etc.

### Helper Files

`parserCalls.go` and `commandUtilities.go` some helpful functions that will allow the command handlers to interact with the database \
`help.go` has some pre-made strings that describe how to use some commands

# Command-line tool

The command line tool, crewCLI, is meant for a user with elevated privileges to make changes to the database without directly using MySQL. The tool is invoked with ./crewCLI and depending on the arguments given in the command line, it has different functions. Each option will be discussed in the following section. crewCLI does not return anything and on failure simply prints the error to stdout and closes.

## CLI Arguments

### -h: help

Example invocation: ./crewCLI -h

The -h flag prints a help menu to stdout. No other argument flags can be used with -h.

### -a: airports

The -a flag is used to edit or view the Airports table in the database. There are four optional flags that must be used in conjunction with the -a flag: -i, -d, -l, and -h.

\-h prints a help menu for all airport related commands to stdout.

Example invocation: ./crewCLI -a -h

\-i allows the user to insert a new airport entry into the Airports table in the database. Two additional arguments are provided with -i. The first is the IATA code of the airport to be inserted. The second is an optional comment.

Example invocation: ./crewCLI -a -i "KBLI" "Bellingham International Airport"

\-d allows the user to delete an airport from the Airports table. One additional argument must be provided: the IATA code of the airport to be deleted.

Example invocation: ./crewCLI -a -d "KAWO"

\-l prints all of the airports in the Airports table to stdout. Takes no additional arguments.

Example invocation: ./crewCLI -a -l

### -r: roles

The -r flag is used to edit or view the Roles table in the database. The architecture is the same as the -a flag with four optional flags: -i, -d, -l, and -h.

\-h prints a help menu for all role related commands to stdout.

Example invocation: ./crewCLI -r -h

\-i allows the user to insert a new role into the Roles table. Two additional arguments are needed. First, the name of the new role. Second, the description of the role.

Example invocation: ./crewCLI -r -i "MP" "Mission Pilot"

\-d deletes an entry from the Roles table. The abbreviated name of the role must be provided alongside the flag.

Example invocation: ./crewCLI -r -d "AP"

\-l prints all the entries in the Roles table to stdout. No additional arguments are provided.

Example invocation: ./crewCLI -r -l

### -p: purge

Purge is used to delete members from the database. The optional flags that coincide with purge determine from which tables and how thoroughly the user is removed from the system. The standard purge command has no additional arguments. Providing just a phone number with the purge flag will delete that user from all tables not related to flight requests in the database. The phone number provided must have the country code prepended to it.

Example invocation: ./crewCLI -p "11234567890"

\-h prints a help menu for all purge related commands to stdout.

Example invocation: ./crewCLI -p -h

\-a deletes all users added by the provided phone number, including the phone number itself. The main purpose of this command is to remove any bad actors inviting those who should not be in the system.

Example invocation: ./crewCLI -p -a "11234567890"

\-r deletes all users added by the provided phone number recursively. All users added by the given phone number are deleted and all users added by those phone numbers are deleted and so on.

Example invocation: ./crewCLI -p -r "11234567890"

\-n deletes the specified user from all tables related to flight requests. This method is mainly used for debugging, but if a bad actor is able to get into the system and make flight requests then this flag will need to be used.

Example invocation: ./crewCLI -p -n "11234567890"

# IsCotDown

## Purpose and Functionality

IsCotDown is part of a system on the product owner's machine designed to see if crewsOutThere is running or not. On the product owner's machine there is a script that gets invoked at the top of every hour as designated by a crontab. The script is in the directory /crew/iscotdown when ssh'ing in as user crew. The script itself is called isServerDown.sh. When invoked the script will curl crewsOutThere on the extension /status. This is where the function ReceiveTest in HttpServ.go gets used. If crewsOutThere is running, then it will receive the curl on port 3000/status and call ReceiveTest which will simply respond with the string "running". If this is the case then the script does nothing else. If crewsOutThere is not running then the serve does not write a response back and the script receives an empty response. Then it will echo the current time into the file sentStatus.txt in the same directory and invoke iscotDown which will send an SMS message to a predefined user in main saying: "cot is down". Another important thing about the script is that it will check to see if the sentStatus.txt file has been edited in the last 8 hours and if it hasn't then it won't echo the time into the file and will not send out a text message. This way if the system goes down it will notify the defined person the first hour it is down and then if the crewsOutThere service remains down it will not send out another message for 8 hours to avoid spamming crewsOutThere maintainers.

# CrewsControl

## What is CrewsControl

CrewsControl is a version of the crewsOutThere that is designed to interact with a MySQL database in a docker and do all I/O through the command line instead of Twilio which allows for an isolated testing environment. Because of CrewsControl is a derivative of crewsOutThere, every time major changes are made within crewsOutThere, a new version of CrewsControl must be created. However, there are only a few places within crewsControl that must be changed to make it function properly.

## CrewsControl command line interaction

When using CrewsControl the user will be in an infinite while loop giving text input acting as a user texting the system. The user can just enter a command and will be interpreted as a default user. But if the user wants to simulate messaging the system as a user other than the default user they can type the number they want to message as followed by a colon, directly followed by the message they want to send such as: "9999999999:I want to be an MO". Also, users do not need to worry about prepending a 1 to the number they want to simulate as crewsControl will do that for them. CrewsControl then simulates receiving messages from the system synchronously or asynchronously by prepending asynchronous messages with a tab character. Then for each message the system sends out it will append the phone number of the user that message is going to so it makes it easy for the person interacting with CrewsControl to see what is occurring. Note that a synchronous message is a message the system sends back to someone making a request to the system, whereas an asynchronous message is a message someone receives due to a different user interacting with the system.

## How to Build CrewsControl

To build a new version of CrewsControl, start by deleting the old version, and then copying the current version of CrewsOutThere and renaming it to CrewsControl, then there are a few sections in the code that need replacing.

### CommandFly.go

In CommandFly.go we need to change how messages go out.

#### MessageUser

We need to replace the code here that interacts with Twilio instead with this simple print statement:

fmt.Printf("\\t %s, your number is: %s\\n", message, phone)

#### buildResponseMessage

Because this sends asynchronous messages, we need to prepend a tab character to the message created, so replace the line where the variable "message" is created with:

message := "\\t" + name + " (" + contactedPhone + ") has agreed to your request."

#### buildRequestMessage

We must make a similar change to the creation of the variable "requestMessage" replace it with this:

requestMessage := "\\t" + requesterName + " is building a crew: " + message + " type Yes or No or ignore."

#### inviteUser

Lastly in the inviteUser we will make one last change of this style. Replace the creation of the variable "inviteMessage" with this line:

inviteMessage := fmt.Sprintf("\\t %s is inviting you to CrewsOutThere! Please respond with your name to be added or ignore if this is not meant for you.", inviterName)

### CrewDriver.go

In crewDriver.go we must start by first commenting out a few setup function calls. First we must remove the calls in main to TwilioConnect and InitLogger. The call to ListenAndServe must be changed so it is invoked on a goroutine by changing the line to:

go http.ListenAndServe(":3000", nil)

#### The Interactive Loop

This is more straightforward to set up. After the call to ListenAndServe, paste this code in:

```
        phonePrefix := "%2b"
	for {
		defaultPhone := "11234567890"
		var inText string
		scanner := bufio.NewScanner(os.Stdin)

		fmt.Print("\n\nEnter Text: ")
		if scanner.Scan() {
			inText = scanner.Text()
		}

		// If user input phone number, parse it for use
		inputPhone, request := splitStringByFirstColon(inText)
		if inputPhone != "" {
			// Need to prepend a 1 to non-default phones to pass verification
			defaultPhone = "1" + inputPhone
			inText = request
		}

		defaultPhone = phonePrefix + defaultPhone

		fmt.Printf("Phone number: %s\nMessage: %s\n", defaultPhone, inText)

		response := command.ValidateAndParse(inText, defaultPhone, time.Now().UnixMilli())
		fmt.Printf("\nRESPONSE (%d chars): %s\n", len(response), response)
	}

}

// Used to allow us to specify what phone number we want to message as
func splitStringByFirstColon(input string) (string, string) {
	index := strings.Index(input, ":")
	if index == -1 {
		// Return empty strings if colon is not found
		return "", ""
	}

	phone_number := input[:index]
	request := input[index+1:]

	return phone_number, request
}
```

### DBAdminConnect

One change needs to be made to DBAdminConnect in connectDB.go. The Value in the field User must be changed from: "cot.admin" to "root" unless you create a user in your docker database named admin.

### Cot.conf

There are two fields that need to be changed in the local cot.conf file. The db_admin_password and db_ip fields need to be changed to:

db_admin_pw:\[your_docker_db_password\]

db_ip:127.0.0.1:13306

### ConfParse.go

Because this will be running in a local environment, unless a cot.conf file is created in /etc in the local environment, in the InitConf function make sure it tries to read in the cot.conf from the relative path in the encryption folder instead of from /etc.

# MySQL Docker Server on Ubuntu

CrewsControl requires a local MySQL database to connect to, so using a docker provides an ideal solution to create an isolated testing database and environment for CrewsControl.

## Reference Guide

The docker was initially set up on a computer running Ubuntu 22.04 following the guide at this [link](https://hevodata.com/learn/docker-mysql/).

## General Usage Once Installed

In order for crewsControl to work, we need access to the MySQL docker database and populate it with data. Once installed, run the docker via this command: sudo docker run -p 13306:3306 --name cotdb -eMYSQL_ROOT_PASSWORD=\[my_docker_db_password\] -d mysql:latest

This command will get the docker running as well as the MySQL server, however the server may take some time to set up so do not be surprised if the next command gives an error. This will in most cases due to the server not being finished starting up. After starting the docker, we want to connect to the database because in the new docker the database will have no data so we must populate. Connect by executing this command:

mysql --host=127.0.0.1 --port=13306 -u root -p

There is a script that when executed within a MySQL shell session will create and populate a cotdb database with mock data to have the same structure as the database used in crewsOutThere with a few test members as well. When in the MySQL interactive session enter this command:

source /path/to/file/named/cot.sql

When this is complete crewsControl will be able to connect to this database and use it to do isolated testing of the crewsOutThere system.