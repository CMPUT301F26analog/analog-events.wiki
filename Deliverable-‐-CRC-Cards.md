Role 5: Core classes (Campsite, Reservation, Profile, etc.)


## Campsite

Responsibilities:

- Allows campsite owners to register a campsite in the listing.
- Allows campsite owners to edit information on existing campsites.
- Entrants can search for campsites and view campsite information.
- Stores the campsite information, such as name, location, price, images, amenities, and rules.
- Keeps track of campsite availability and allows campsites to be included in the lottery.

Collaborators:

- CampsiteOwner
- AvailabilitySchedule
- Reservation
- Lottery
- CampsiteRating


## Reservation

Responsibilities:

- Whichever entrant wins the lottery gets the opportunity to make a reservation.
- Entrants can choose dates based on the campsite availability.
- Model needs to keep track of what dates are chosen by the entrants and what campsite they are for.
- Entrants should be able to view previous and current reservations.
- Entrants should be able to cancel all or any of the current reservations.
- Campsite owners are permitted to reject reservation requests.
- Model needs to track reservation status, such as confirmed, cancelled, or rejected.

Collaborators:

- Campsite
- Profile
- AvailabilitySchedule
- Notification

## Profile

Responsibilities:

- Users are able to create and manage their profiles.
- User profiles contain information that can be deleted or modified such as name, email, phone number, and profile picture.
- User can choose on if they would like to receive notifications or not.
- The application identifies each user via their devices.
- Users can have different roles but not restricted to one such as: Entrant, Campsite owner, and Admin.
- Profiles are associated with reservations and lottery waiting-list entries.

Collaborators:

- Reservation
- WaitingList
- WaitlistEntry
- Notification
- CampsiteOwner

## AvailabilitySchedule

Responsibilities:

- Campsite owners can decide what days to list their campsite available for and be able to modify them.
- Entrants who win the lottery can select the dates based on campsite availability.
- Model needs to keep track of dates that are already blocked with booking. (Assuming one reservation per campsite per night.)
- Owners can view the dates their campsite is booked for.
- The Model should prevent two reservations from booking the same campsite for overlapping dates resulting in conflicts. (Check-in and check-out dates should be considered separately, as another entrant may be able to check in on the same day the previous entrant checks out. This needs to be confirmed with the TA.)

Collaborators:

- Campsite
- Reservation
- CampsiteOwner

## CampsiteOwner

Responsibilities:

- Owners can register one or many campsites, and also be able to view or edit their information including details, images and amenities.
- Owners can create and manage lotteries for one or multiple campsites.
- Owners can view campsite availabilities and active, past, and cancelled reservations.
- Owners can manage campsite availabilities and reject reservation requests.
- Owners can view entrants on their lottery waiting lists.
- Owners are permitted to send notifications and message entrants, they are also able to view previously sent notifications.

Collaborators:

- Profile
- Campsite
- AvailabilitySchedule
- Reservation
- Lottery
- WaitingList
- Notification


## CampsiteRating

Responsibilities:

- Entrants should be able to give ratings to campsites (US 01.13.01).
- Campsite listings should display rating information (US 01.01.04).
- The model needs the ratings to be correctly associated with respective campsites. 
- Model can track particular entrant ratings to manage individual submissions. 
- Model can calculate an overall rating using the ratings submitted by entrants.

Collaborators:

- Campsite
- Profile


Role 6: Workflow classes (Lottery, WaitingList, Notification, etc.)

This page presents our initial object-oriented analysis of the application. It identifies the main classes, their responsibilities, and how they work together to support the app’s requirements.

## QRCode


Responsibilities: 
- Represents a unique QR code linked to a campsite listing.
- Provides the listing link when the code is scanned.
- The owner generates the unique code for a campsite, and scanning it opens the campsite listing.

Collaborators:
- Campsite
- CampsiteOwner


## Image

Responsibilities: 
- Represents an uploaded campsite or profile image and stores its location.
- Links the image to the campsite or profile it belongs to.

Collaborators:
- Campsite
- Profile
- Admin
- CampsiteOwner
***


## Message:

Responsibilities: 
- Represents a message sent by a campsite owner to an entrant reserving their campsite.
- Stores the sender, recipient, message text, and time sent.
- It can be sent to an entrant with a current or future reservation, and past conversations are archived.

Collaborators:
- Profile 
- Reservation 
- Admin
- CampsiteOwner
- Campsite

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
- CampsiteOwner

## Notification


Responsibilities: 
- Represents a message sent to an entrant.
- Stores the details of the message sent (who receives it, what it says, and whether it was delivered or read).
- Keeps a record of notifications sent so users can view their notification history.
- Lets campsite owners view notifications they have sent.
- Follows each user’s notification preferences when sending notifications.

Collaborators:
- LotteryDrawService 
- Profile 
- Reservation 
- CampsiteOwner
- WaitingList

***

***
