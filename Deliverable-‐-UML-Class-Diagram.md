# UML Class Diagram

This page holds BirchBark's class diagram. The **full Part 3 diagram** is linked first. Below it, the **model layer** is drawn as four smaller diagrams, one per area of the app, so each one is readable on screen. They are written in Mermaid, which GitHub draws from text, so they can be kept in sync with the code by editing this page.

**How to read the diagrams**

|Notation|Meaning|
|-|-|
|`<<data>>`|Kotlin `data class`: plain data saved to and loaded from Firestore|
|`<<object>>`|Kotlin `object`: one shared instance holding pure logic (no Firestore), unit tested|
|`<<enumeration>>`|Kotlin `enum class`|
|`<<interface>>`|Kotlin `interface`|
|`<<repository>>`|The only kind of class that talks to Firestore. Calls are asynchronous and report back through callbacks|
|`A --> B`|A uses or holds a reference to B|
|`A ..|> B`|
|`"1" --> "0..\\\*"`|Multiplicity: one A is linked to zero or more B|

All dates are stored as epoch milliseconds (`Long`). Users are identified by their device's Firebase Installation ID (FID).

\---

## Full diagram (Project Part 3)

The complete diagram, including every screen, as of Project Part 3. Open it in a new tab and zoom in.

[**BirchBark\_UML.png**](https://github.com/CMPUT301F26analog/analog-events/blob/dev/doc/BirchBark_UML.png)

The diagrams below cover the model classes in more detail and include the Project Part 4 additions (winner draw, reservations, booked dates, notifications).

\---

## 1\. Lotteries and waitlists

**User stories:** US 01.01.06, 01.02.01, 01.02.02, 02.04.01, 02.04.03 to 02.04.07, 02.09.01

A `Lottery` is checked by `LotteryValidator`, which runs every `LotteryRule` before `LotteryRepository` saves it. `LotteryStatusCalculator` decides whether registration is scheduled, open, closed or drawn. Entrants join and leave through `WaitlistRepository`; owners watch the waitlist through `OwnerWaitlistRepository`.

```mermaid
classDiagram
    direction TB

    class Lottery {
        <<data>>
        +id: String
        +campsiteIds: List\\\~String\\\~
        +ownerId: String
        +registrationStart: Long
        +registrationEnd: Long
        +bookingStart: Long
        +bookingEnd: Long
        +numWinners: Int
        +waitlistCapacity: Int?
        +drawn: Boolean
    }

    class LotteryStatus {
        <<enumeration>>
        SCHEDULED
        OPEN
        CLOSED
        DRAWN
    }

    class LotteryStatusCalculator {
        <<object>>
        +status(lottery: Lottery, now: Long) LotteryStatus
    }

    class RegistrationChecker {
        <<object>>
        +isOpen(lottery: Lottery, now: Long) Boolean
    }

    class WaitlistChecker {
        <<object>>
        +isFull(lottery: Lottery, currentSize: Int) Boolean
    }

    class EditPermission {
        <<object>>
        +canEdit(lottery: Lottery) Boolean
    }

    class CurrentLottery {
        <<object>>
        +pick(lotteries: List\\\~Lottery\\\~) Lottery?
    }

    class LotteryRule {
        <<interface>>
        +message: String
        +isValid(lottery: Lottery) Boolean
    }
    class RegistrationPeriodRule {
        <<object>>
    }
    class BookingPeriodRule {
        <<object>>
    }
    class NumWinnersRule {
        <<object>>
    }
    class WaitlistCapacityRule {
        <<object>>
    }

    class LotteryValidator {
        <<object>>
        +validate(lottery: Lottery) List\\\~String\\\~
    }

    class LotteryRepository {
        <<repository>>
        +getLottery(id: String, callback: LoadCallback)
        +createLottery(lottery: Lottery, callback: SaveCallback)
        +updateLottery(lottery: Lottery, callback: SaveCallback)
        +getLotteriesForCampsite(campsiteId: String, callback: ListCallback)
        +getLotteryForCampsite(campsiteId: String, callback: LoadCallback)
    }

    class WaitlistRepository {
        <<repository>>
        +joinWaitlist(lotteryId: String, userId: String, onResult, onFailure)
        +isOnWaitlist(lotteryId: String, userId: String, onResult, onFailure)
        +leaveWaitlist(lotteryId: String, userId: String, onResult, onFailure)
    }

    class OwnerWaitlistRepository {
        <<repository>>
        +observeWaitlist(lotteryId: String, onResult, onFailure) ListenerRegistration
        +loadEntrantName(userId: String, onResult)
    }

    RegistrationPeriodRule ..|> LotteryRule
    BookingPeriodRule ..|> LotteryRule
    NumWinnersRule ..|> LotteryRule
    WaitlistCapacityRule ..|> LotteryRule
    LotteryValidator "1" --> "4" LotteryRule : runs
    LotteryStatusCalculator --> LotteryStatus : returns
    LotteryStatusCalculator --> Lottery
    RegistrationChecker --> LotteryStatusCalculator
    WaitlistChecker --> Lottery
    EditPermission --> Lottery
    CurrentLottery --> Lottery
    LotteryRepository --> LotteryValidator : validates before saving
    LotteryRepository --> EditPermission : refuses edits after draw
    LotteryRepository "1" --> "0..\\\*" Lottery : saves / loads
    WaitlistRepository --> RegistrationChecker
    WaitlistRepository --> WaitlistChecker
```

\---

## 2\. Winner draw and reservations (Project Part 4)

**User stories:** US 01.04.01, 01.04.03, 01.06.01, 01.06.02, 02.05.01, 02.06.01, 02.07.01 to 02.07.03, 02.08.01, 02.11.01

When registration closes, `ReservationRepository.runDrawIfDue` reads the waitlist, uses `LotteryDraw` to pick winners and build one `PENDING` `Reservation` per winner, and saves them in the same Firestore transaction that marks the lottery `drawn`, so the draw can only ever happen once. When a winner accepts, `confirm` marks the reservation `CONFIRMED` and copies in their contact details so the owner can see who booked. Each confirmed stay is also kept as a `CampsiteBooking` (dates only, no personal data) that every user can read; `AvailableDates` uses those bookings to show winners which days are still free.

```mermaid
classDiagram
    direction TB

    class Reservation {
        <<data>>
        +id: String
        +lotteryId: String
        +campsiteId: String?
        +entrantId: String
        +ownerId: String
        +startDate: Long?
        +endDate: Long?
        +status: ReservationStatus
        +createdAt: Long
        +entrantName: String?
        +entrantEmail: String?
        +entrantPhone: String?
    }

    class ReservationStatus {
        <<enumeration>>
        PENDING
        CONFIRMED
        DECLINED
        CANCELLED
        REJECTED
    }

    class CampsiteBooking {
        <<data>>
        +id: String
        +campsiteId: String
        +startDate: Long
        +endDate: Long
    }

    class LotteryDraw {
        <<object>>
        +drawWinners(entrantIds: List\\\~String\\\~, numWinners: Int, random: Random) List\\\~String\\\~
        +buildReservationId(lotteryId: String, entrantId: String) String
        +buildReservations(lottery: Lottery, winnerIds: List\\\~String\\\~, now: Long) List\\\~Reservation\\\~
    }

    class ReservationRepository {
        <<repository>>
        +runDrawIfDue(lottery: Lottery, now: Long, onResult, onFailure)
        +getReservationsForEntrant(entrantId: String, onResult, onFailure)
        +getReservationsForOwner(ownerId: String, onResult, onFailure)
        +confirm(reservationId, name, email, phone, onSuccess, onFailure)
        +updateStatus(reservationId: String, status: ReservationStatus, onSuccess, onFailure)
    }

    class AvailableDates {
        <<object>>
        +firstBookableDay(lottery: Lottery) LocalDate
        +lastBookableDay(lottery: Lottery) LocalDate
        +bookedDays(bookings: List\\\~CampsiteBooking\\\~) Set\\\~LocalDate\\\~
        +freeRanges(lottery: Lottery, bookings: List\\\~CampsiteBooking\\\~) List\\\~Pair\\\~
        +label(ranges: List\\\~Pair\\\~) String
        +problemWith(lottery, bookings, firstDay: LocalDate, lastDay: LocalDate) String?
    }

    class BookedDates {
        <<object>>
        +forCampsite(reservations: List\\\~Reservation\\\~, campsiteId: String) List\\\~Reservation\\\~
        +label(booked: List\\\~Reservation\\\~) String
    }

    class OwnerReservationTab {
        <<enumeration>>
        ACTIVE
        PAST
        CANCELLED
    }

    class OwnerReservationTabs {
        <<object>>
        +tabOf(reservation: Reservation, now: Long) OwnerReservationTab
        +forTab(reservations: List\\\~Reservation\\\~, tab: OwnerReservationTab, now: Long) List\\\~Reservation\\\~
    }

    class Lottery {
        <<data>>
    }

    Lottery "1" --> "0..numWinners" Reservation : draw creates
    Reservation --> ReservationStatus
    Reservation "1" --> "0..1" CampsiteBooking : confirmed stay
    LotteryDraw --> Lottery
    LotteryDraw --> Reservation : builds
    ReservationRepository --> LotteryDraw : runs the draw
    ReservationRepository "1" --> "0..\\\*" Reservation : saves / loads
    AvailableDates --> Lottery : booking period
    AvailableDates --> CampsiteBooking : days taken
    BookedDates --> Reservation
    OwnerReservationTabs --> Reservation
    OwnerReservationTabs --> OwnerReservationTab : returns
```

\---

## 3\. Notifications (Project Part 4)

**User stories:** US 01.03.01, 01.03.02, 01.05.01, 01.07.02, 01.10.01, 02.10.01, 02.10.02, 02.12.01, 03.08.01, 03.12.01

Notifications are in-app messages stored in a top-level `notifications` collection, one document per recipient. `NotificationRepository` is the only class that reads or writes them. Before sending, it checks each recipient's opt-out choice (`notificationPrefs/{fid}`, US 01.10.01) and skips anyone who turned notifications off. `DrawNotifications` builds the win and lose messages for a draw.

```mermaid
classDiagram
    direction TB

    class AppNotification {
        <<data>>
        +id: String
        +recipientId: String
        +senderId: String
        +type: NotificationType
        +title: String
        +body: String
        +lotteryId: String?
        +createdAt: Long
        +read: Boolean
    }

    class NotificationType {
        <<enumeration>>
        LOTTERY\\\_WON
        LOTTERY\\\_LOST
        WAITLIST\\\_MESSAGE
        RESERVATION\\\_CONFIRMED
        RESERVATION\\\_CANCELLED
        OWNER\\\_MESSAGE
    }

    class DrawNotifications {
        <<object>>
        +buildId(lotteryId: String, entrantId: String) String
        +build(lottery: Lottery, entrantIds: List\\\~String\\\~, winnerIds: List\\\~String\\\~, optedOut: Set\\\~String\\\~, now: Long) List\\\~AppNotification\\\~
    }

    class NotificationRepository {
        <<repository>>
        +isEnabled(fid: String, onResult, onFailure)
        +setEnabled(fid: String, enabled: Boolean, onSuccess, onFailure)
        +getOptedOut(fids: List\\\~String\\\~, onResult, onFailure)
        +send(notifications: List\\\~AppNotification\\\~, onResult, onFailure)
        +getInbox(recipientId: String, onResult, onFailure)
        +getSentBy(senderId: String, onResult, onFailure)
        +getAll(onResult, onFailure)
        +markRead(id: String, onSuccess, onFailure)
    }

    class Lottery {
        <<data>>
    }

    AppNotification --> NotificationType
    DrawNotifications --> Lottery : sender is the owner
    DrawNotifications --> AppNotification : builds
    NotificationRepository "1" --> "0..\\\*" AppNotification : sends / loads
```

\---

## 4\. Campsites and users

**User stories:** US 01.01.01 to 01.01.05, 01.07.03, 01.08.01, 01.09.01, 02.01.01 to 02.01.04, 02.03.01, 03.01.01, 03.02.01, 03.04.01, 03.05.01, 03.11.01

A `Campsite` is checked by `CampsiteValidator` (every `CampsiteRule`) before `CampsiteRepository` saves it. `CampsiteFilter` applies the entrant's search filters. Users are signed in by their device (`Authenticator`) and stored as a `UserProfile`, which can hold more than one role.

```mermaid
classDiagram
    direction TB

    class Campsite {
        <<data>>
        +id: String
        +ownerId: String
        +name: String
        +location: String
        +description: String
        +maxOccupancy: Int
        +latitude: Double?
        +longitude: Double?
        +imageUrl: String?
        +tags: List\\\~String\\\~
        +price: Double?
        +rules: String
        +cancellationPolicy: String
        +ratingTotal: Int
        +ratingCount: Int
        +averageRating() Double?
        +matchesSearch(keyword: String) Boolean
    }

    class CampsiteRule {
        <<interface>>
        +message: String
        +isValid(campsite: Campsite) Boolean
    }
    class CampsiteNameRule {
        <<object>>
    }
    class CampsiteLocationRule {
        <<object>>
    }
    class MaxOccupancyRule {
        <<object>>
    }

    class CampsiteValidator {
        <<object>>
        +validate(campsite: Campsite) List\\\~String\\\~
    }

    class CampsiteRepository {
        <<repository>>
        +getCampsite(id: String, callback: LoadCallback)
        +getCampsitesByOwner(ownerId: String, callback: ListCallback)
        +getAllCampsites(callback: ListCallback)
        +createCampsite(campsite: Campsite, callback: SaveCallback)
        +updateCampsite(campsite: Campsite, callback: SaveCallback)
        +deleteCampsite(id: String, callback: DeleteCallback)
    }

    class EntrantFilters {
        <<data>>
        +location: String
        +startDate: LocalDate?
        +endDate: LocalDate?
        +minOccupancy: Int?
        +minRating: Double?
        +activeCount: Int
    }

    class CampsiteFilter {
        <<object>>
        +apply(campsites, filters, lotteries) List\\\~Campsite\\\~
        +matches(campsite, filters, lotteries) Boolean
    }

    class UserProfile {
        <<data>>
        +fid: String
        +firstName: String
        +lastName: String
        +email: String
        +phoneNumber: String
        +userName: String
        +roles: List\\\~String\\\~
        +authUid: String
        +registrationComplete: Boolean
    }

    class UserRepository {
        <<repository>>
        +profiles: List\\\~UserProfile\\\~
        +validateProfile(profile: UserProfile) String?
        +registerProfile(...)
        +getProfile(...)
        +updateProfile(...)
        +setRole(...)
        +removeProfile(...)
    }

    class Authenticator {
        <<repository>>
        +checkForAccount(callback: Callback)
    }

    class ProfileDeletionCoordinator {
        +deleteProfile(...)
    }

    CampsiteNameRule ..|> CampsiteRule
    CampsiteLocationRule ..|> CampsiteRule
    MaxOccupancyRule ..|> CampsiteRule
    CampsiteValidator "1" --> "3" CampsiteRule : runs
    CampsiteRepository --> CampsiteValidator : validates before saving
    CampsiteRepository "1" --> "0..\\\*" Campsite : saves / loads
    CampsiteFilter --> EntrantFilters
    CampsiteFilter --> Campsite
    UserProfile "1" --> "0..\\\*" Campsite : owns (ownerId)
    Authenticator --> UserProfile : finds by device
    UserRepository "1" --> "0..\\\*" UserProfile : saves / loads
    ProfileDeletionCoordinator --> UserRepository
```

\---

## Keeping this page up to date

When you add or change a model class, update the diagram for its area in the same week:

1. Click **Edit** on this page.
2. Find the area's `mermaid` block and add the class, its fields and its public functions, using the same format as the classes around it.
3. Add a relationship line if it uses or holds another class.
4. Check the preview draws before saving. A typo makes GitHub show the raw text instead of the diagram.

Diagrams written with help from Claude, see LLM.md.

