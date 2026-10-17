Role 5: Core classes (Campsite, Reservation, Profile, etc.)


## Campsite

Responsibilities:
- Store campsite details such as name, location, description, maximum occupancy, price, rating, images, rules, and cancellation policy.
- Keep track of the campsite's availability.
- Allow campsite details to be updated by the owner.
- Provide campsite information for users to view and search.

Collaborators:
- CampsiteOwner
- AvailabilitySchedule
- Reservation
- Lottery
- CampsiteRating


## Reservation

Responsibilities:
- Store reservation details including the entrant, campsite, and selected dates.
- Keep track of the reservation status (confirmed, cancelled, or rejected).
- Allow entrants to cancel their reservations.
- Keep records of active, past, and cancelled reservations.
- Ensure reserved dates are reflected in the campsite's availability.

Collaborators:
- Campsite
- Profile
- AvailabilitySchedule
- Notification


## Profile

Responsibilities:
- Store user information such as name, email, phone number, and profile image.
- Allow users to update or delete their profile information.
- Keep track of user roles and permissions (entrant, campsite owner, or administrator).
- Store user notification preferences.
- Associate users with their reservations and waitlist entries.

Collaborators:
- Reservation
- WaitingList
- WaitlistEntry
- Notification
- CampsiteOwner


## AvailabilitySchedule

Responsibilities:
- Store the dates when a campsite is available for reservation.
- Keep track of dates that are already booked.
- Allow campsite owners to update available dates.
- Provide available dates to eligible entrants when making reservations.
- Prevent conflicting reservations for the same campsite and dates.

Collaborators:
- Campsite
- Reservation
- CampsiteOwner


## CampsiteOwner

Responsibilities:
- Represent an owner who can register and manage campsites.
- Keep track of the campsites registered by the owner.
- Allow the owner to update campsite information and availability.
- Provide access to active, past, and cancelled reservations for their campsites.

Collaborators:
- Profile
- Campsite
- AvailabilitySchedule
- Reservation
- Lottery


## CampsiteRating

Responsibilities:
- Store a rating given by an entrant to a campsite.
- Associate each rating with the campsite and the entrant who submitted it.
- Provide rating information used to display the campsite's overall rating.

Collaborators:
- Campsite
- Profile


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
- Stops new people from joining the list.
- Shows the list to the authorized people.

Collaborators:

- Profile
- WaitlistEntry
- Lottery


## WaitlistEntry


Responsibilities: 
- Represents one person’s entry in one lottery’s waitlist.
- Keeps track of one person's entry (when they joined and whether they are still waiting, won, lost, or left).

Collaborators:
- WaitingList
- Lottery 
- Profile


## Notification


Responsibilities: 
- Represents a message sent to an entrant.
- Stores the details of the message sent (who receives it, what it says, and whether it was delivered or read).

Collaborators:
- LotteryDrawService 
- Profile 
- Reservation 

