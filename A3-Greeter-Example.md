# The greeter application
This application is a basic example for 1DV600 and should showcase how to write manual and automated tests for an applicaton.

## Vision
The greeter application shows a friendly greeting message in the user console. This can for example be run when a user logs into a console based system. For example ssh into a server.

## Use-Cases

### UC1 Store a Name
Precondition: none.
Postcondition: a __name__ is stored

#### Main scenario
1. Starts when a user wants to store their name into Greeter application
2. The system asks for a name
3. The __User__ provides the name
4. The system stores the __name__ and presents that it has been stored

#### Alternate scenarios
* 3.a The user provides an empty name
 * 3.a.1 The system shows an error message
 * 3.a.2 Goto Step 2. in Main Scenario

![UC1](http://yuml.me/3bda7d6a.png)

### UC2 Be Greeted
Precondition: none.
Postcondition: A user has been greeted

#### Main scenario
* 1. User starts the greeter application
* 2. System shows a greeting message including the __name__ and the current date.
 
#### Alternate scenarios
* 2.a The User has not stored a name
 * 2.a.1 Goto "UC1 Store a Name"
 * 2.a.2 Goto Step 2. in Main scenario

![UC1](http://yuml.me/8269c551.png)

## Test-Cases

### TC1.1 Store name successful
Use case: UC1 Store a Name
Scenario: 
![Scenario](http://yuml.me/567ad1fe.png)

The main scenario of UC1 is tested where a user stores their name successfully. 

Precondition: There must NOT be a name.txt file in ./Greeter/data, remove it if its there.

#### Test steps
* Start the app
* System shows "Fill in a username:"
* Enter the name "Johnny" and press enter

### Expected 
* The system should show the text "Name Johnny Stored" 
* Also output from UC2.

### TC1.2 Store empty name force reprompt
Use case: UC1 Store a Name
Scenario: 
![Scenario](http://yuml.me/e3c33b8d.png)

The alternate scenario where the user enters an empty username and is forced to enter a new username. 

Precondition: There must NOT be a name.txt file in ./Greeter/data, remove it if its there.

#### Test steps
* Start the app
* System shows "Fill in a username:"
* press enter without entering a name

### Expected 
* The system should show the text "A username must have at least one character, try again" 
* System shows "Fill in a username:" and waits for input

