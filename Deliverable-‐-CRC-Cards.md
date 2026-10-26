
**Role 5: Core classes (Campsite, Reservation, Profile, etc.)**

## Campsite

| Responsibilities | Collaborators |
|---|---|
| Allows campsite owners to register a campsite in the listing. | CampsiteOwner |
| Allows campsite owners to edit information on existing campsites. | AvailabilitySchedule |
| Entrants can search for campsites and view campsite information. | Reservation |
| Stores the campsite information, such as name, location, price, images, amenities, and rules. | Lottery |
| Keeps track of campsite availability and allows campsites to be included in the lottery. | CampsiteRating |

## Reservation

| Responsibilities | Collaborators |
|---|---|
| Whichever entrant wins the lottery gets the opportunity to make a reservation. | Campsite |
| Entrants can choose dates based on the campsite availability. | Profile |
| Model needs to keep track of what dates are chosen by the entrants and what campsite they are for. | AvailabilitySchedule |
| Entrants should be able to view previous and current reservations. | Notification |
| Entrants should be able to cancel all or any of the current reservations. | |
| Campsite owners are permitted to reject reservation requests. | |
| Model needs to track reservation status, such as confirmed, cancelled, or rejected. | |

## Profile

| Responsibilities | Collaborators |
|---|---|
| Users are able to create and manage their profiles. | Reservation |
| User profiles contain information that can be deleted or modified such as name, email, phone number, and profile picture. | WaitingList |
| User can choose on if they would like to receive notifications or not. | WaitlistEntry |
| The application identifies each user via their devices. | Notification |
| Users can have different roles but not restricted to one such as: Entrant, Campsite owner, and Admin. | CampsiteOwner |
| Profiles are associated with reservations and lottery waiting-list entries. | |

## AvailabilitySchedule

| Responsibilities | Collaborators |
|---|---|
| Campsite owners can decide what days to list their campsite available for and be able to modify them. | Campsite |
| Entrants who win the lottery can select the dates based on campsite availability. | Reservation |
| Model needs to keep track of dates that are already blocked with booking. (Assuming one reservation per campsite per night.) | CampsiteOwner |
| Owners can view the dates their campsite is booked for. | |
| The Model should prevent two reservations from booking the same campsite for overlapping dates resulting in conflicts. (Check-in and check-out dates should be considered separately, as another entrant may be able to check in on the same day the previous entrant checks out. This needs to be confirmed with the TA.) | |

## CampsiteOwner

| Responsibilities | Collaborators |
|---|---|
| Owners can register one or many campsites, and also be able to view or edit their information including details, images and amenities. | Profile |
| Owners can create and manage lotteries for one or multiple campsites. | Campsite |
| Owners can view campsite availabilities and active, past, and cancelled reservations. | AvailabilitySchedule |
| Owners can manage campsite availabilities and reject reservation requests. | Reservation |
| Owners can view entrants on their lottery waiting lists. | Lottery |
| Owners are permitted to send notifications and message entrants, they are also able to view previously sent notifications. | WaitingList |
| | Notification |

## CampsiteRating

| Responsibilities | Collaborators |
|---|---|
| Entrants should be able to give ratings to campsites (US 01.13.01). | Campsite |
| Campsite listings should display rating information (US 01.01.04). | Profile |
| The model needs the ratings to be correctly associated with respective campsites. | |
| Model can track particular entrant ratings to manage individual submissions. | |
| Model can calculate an overall rating using the ratings submitted by entrants. | |


Role 6: Workflow classes (Lottery, WaitingList, Notification, etc.)

This page presents our initial object-oriented analysis of the application. It identifies the main classes, their responsibilities, and how they work together to support the app’s requirements.

## QRCode

| Responsibilities | Collaborators |
|---|---|
| Represents a unique QR code linked to a campsite listing. | Campsite |
| Provides the listing link when the code is scanned. | CampsiteOwner |
| The owner generates the unique code for a campsite, and scanning it opens the campsite listing. | |

## Image

| Responsibilities | Collaborators |
|---|---|
| Represents an uploaded campsite or profile image and stores its location. | Campsite |
| Links the image to the campsite or profile it belongs to. | Profile |
| | Admin |
| | CampsiteOwner |

## Message

| Responsibilities | Collaborators |
|---|---|
| Represents a message sent by a campsite owner to an entrant reserving their campsite. | Profile |
| Stores the sender, recipient, message text, and time sent. | Reservation |
| Can be sent to an entrant with a current or future reservation; past conversations are archived. | Admin |
| | CampsiteOwner |
| | Campsite |

## Lottery

| Responsibilities | Collaborators |
|---|---|
| Stores the lottery’s campsites, registration and booking periods, winner count, optional waitlist capacity, and status. | Campsite |
| Coordinates with the draw process when registration ends. | WaitingList |
| Keeps track of whether registration is open or closed. | LotteryDrawService |

## LotteryDrawService

| Responsibilities | Collaborators |
|---|---|
| Starts the lottery draw after registration closes. | Lottery |
| Gets eligible entrants from the waitlist and selects winners. | WaitingList |
| Updates the draw results. | WaitlistEntry |
| Creates the result notification. | Notification |

## WaitingList

| Responsibilities | Collaborators |
|---|---|
| Keeps the list of people waiting for a campsite. | Profile |
| Adds people when they join and removes them when they leave. | WaitlistEntry |
| Stops new people from joining the list. | Lottery |
| Shows the list to authorized people. | |

## WaitlistEntry

| Responsibilities | Collaborators |
|---|---|
| Represents one person’s entry in one lottery’s waitlist. | WaitingList |
| Keeps track of when they joined and whether they are waiting, won, lost, or left. | Lottery |
| | Profile |
| | CampsiteOwner |

## Notification

| Responsibilities | Collaborators |
|---|---|
| Represents a message sent to an entrant. | LotteryDrawService |
| Stores who receives it, what it says, and whether it was delivered or read. | Profile |
| Keeps a record of notifications so users can view their history. | Reservation |
| Lets campsite owners view notifications they have sent. | CampsiteOwner |
| Follows each user’s notification preferences. | WaitingList |
