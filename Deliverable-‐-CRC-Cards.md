Role 5: Core classes (Campsite, Reservation, Profile, etc.)

Role 6: Workflow classes (Lottery, WaitingList, Notification, etc.)



This page presents our initial object-oriented analysis of the application. It identifies the main classes, their responsibilities, and how they work together to support the app’s requirements.


## Lottery
Represents a campsite lottery and stores its dates, winner limit, and status. It tracks when registration closes and coordinates the draw.

Responsibilities: 


Collaborators:


Related stories:


## LotteryDrawService
Runs the draw after registration closes, selects eligible winners, and updates their waitlist entries.

Responsibilities: 


Collaborators:


Related stories:


## WaitingList
Represents the entrants who have joined a particular lottery. It manages joining, leaving, and retrieving the list of entrants.

Responsibilities: 


Collaborators:


Related stories:


## WaitlistEntry
Represents one entrant’s place in one lottery’s waitlist. It records when they joined and their status or draw outcome.

Responsibilities: 


Collaborators:


Related stories:


## Notification
Represents a message for an entrant, such as a lottery result or reservation update. It stores the message, recipient, time, and delivery status.

Responsibilities: 


Collaborators:


Related stories:
