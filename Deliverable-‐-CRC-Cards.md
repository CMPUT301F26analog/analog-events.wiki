Role 5: Core classes (Campsite, Reservation, Profile, etc.)

Role 6: Workflow classes (Lottery, WaitingList, Notification, etc.)



This page presents our initial object-oriented analysis of the application. It identifies the main classes, their responsibilities, and how they work together to support the app’s requirements.


## Lottery


Responsibilities: 
- Store the lottery’s campsites, registration and booking periods, winner count, optional waitlist capacity, and status.
- Coordinate with the draw process when registration ends.
- Keep track of whether registration is open or closed.

Collaborators:
- Campsite
- WaitingList
- LotteryDrawService



## LotteryDrawService


Responsibilities: 
- Start the lottery draw after registration closes.
- Get eligible entrants from the waitlist and select winners from the eligible entrants.
- Update the draw results.
- Create the result notification.

Collaborators:
- Lottery 
- WaitingList 
- WaitlistEntry 
- Notification 


## WaitingList


Responsibilities: 
- Keeps the list of people waiting for a campsite.
- Adds people when they join and removes them when they leave.
- Stops new people from joining the list 
- Shows the list to the autorized people

Collaborators:





## WaitlistEntry
Represents one entrant’s place in one lottery’s waitlist. It records when they joined and their status or draw outcome.

Responsibilities: 


Collaborators:





## Notification
Represents a message for an entrant, such as a lottery result or reservation update. It stores the message, recipient, time, and delivery status.

Responsibilities: 


Collaborators:



