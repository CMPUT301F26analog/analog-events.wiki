# UML Class Diagram

This page holds BirchBark's class diagram. The **full Part 3 diagram** is linked first. Below it, the **model layer** (as of Project Part 4) is drawn as six smaller diagrams, one per area of the app, so each one is readable on screen. They are written in Mermaid, which GitHub draws from text, so they can be kept in sync with the code by editing this page.

**How to read the diagrams**

| Notation | Meaning |
|---|---|
| `<<data>>` | Kotlin `data class`: plain data saved to and loaded from Firestore |
| `<<object>>` | Kotlin `object`: one shared instance holding pure logic (no Firestore), unit tested |
| `<<enumeration>>` | Kotlin `enum class` |
| `<<interface>>` | Kotlin `interface` |
| `<<repository>>` | The only kind of class that talks to Firestore. Calls are asynchronous and report back through callbacks |
| `A --> B` | A uses or holds a reference to B |
| `A ..|> B` | A implements interface B |
| `"1" --> "0..*"` | Multiplicity: one A is linked to zero or more B |

All dates are stored as epoch milliseconds (`Long`). Users are identified by their device's Firebase Installation ID (FID).

---

## Full diagram (Project Part 3)

The complete diagram, including every screen, as of Project Part 3. Open it in a new tab and zoom in.

[**BirchBark_UML.png**](https://github.com/CMPUT301F26analog/analog-events/blob/dev/doc/BirchBark_UML.png)

The diagrams below cover the model classes in more detail and include the Project Part 4 additions: winner draw, reservations and campsite capacity, notifications, multi-owner lotteries, reviews and photos.

---

## 1. Lotteries and waitlists

**User stories:** US 01.01.06, 01.02.01, 01.02.02, 02.04.01 to 02.04.07, 02.09.01

A `Lottery` is checked by `LotteryValidator`, which runs every `LotteryRule` before `LotteryRepository` saves it. `LotteryStatusCalculator` decides whether registration is scheduled, open, closed or drawn. Entrants join and leave through `WaitlistRepository`; owners watch the waitlist through `OwnerWaitlistRepository`.

```mermaid
classDiagram
    direction TB

    class Lottery {
        <<data>>
        +id: String
        +campsiteIds: List~String~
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
        +pick(lotteries: List~Lottery~) Lottery?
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
    class LotteryCampsitesRule {
        <<object>>
    }

    class LotteryValidator {
        <<object>>
        +validate(lottery: Lottery) List~String~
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
    LotteryCampsitesRule ..|> LotteryRule
    LotteryValidator "1" --> "5" LotteryRule : runs
    LotteryStatusCalculator --> LotteryStatus : returns
    LotteryStatusCalculator --> Lottery
    RegistrationChecker --> LotteryStatusCalculator
    WaitlistChecker --> Lottery
    EditPermission --> Lottery
    CurrentLottery --> Lottery
    LotteryRepository --> LotteryValidator : validates before saving
    LotteryRepository --> EditPermission : refuses edits after draw
    LotteryRepository "1" --> "0..*" Lottery : saves / loads
    WaitlistRepository --> RegistrationChecker
    WaitlistRepository --> WaitlistChecker
```

---

## 2. Winner draw and reservations (Project Part 4)

**User stories:** US 01.04.01 to 01.04.03, 01.05.01, 01.06.01, 01.06.02, 02.05.01, 02.06.01, 02.07.01 to 02.07.03, 02.08.01, 02.11.01

When registration closes, `ReservationRepository.runDrawIfDue` reads the waitlist, uses `LotteryDraw` to pick winners and build one `PENDING` `Reservation` per winner, and saves them in the same Firestore transaction that marks the lottery `drawn`, so the draw can only ever happen once. A winner picks a campsite (if the lottery had several) and days, checked by `PickDatesForm` and `AvailableDates`. `confirm` then marks the reservation `CONFIRMED`, copies in their contact details so the owner can see who booked, and adds the reservation to one `CampsiteBooking` per night (`BookingNights`). A campground holds up to `Campsite.maxOccupancy` parties a night, so the transaction refuses a night that is already full. Bookings hold dates only, no personal data, so every user can read them. When an owner rejects a reservation, `reject` frees its spot on each night.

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
        +reservationIds: List~String~
    }

    class BookingNights {
        <<object>>
        +id(campsiteId: String, night: LocalDate) String
        +nights(firstDay: LocalDate, lastDay: LocalDate) List~LocalDate~
        +bookingsFor(campsiteId: String, firstDay: LocalDate, lastDay: LocalDate) List~CampsiteBooking~
    }

    class PickDatesForm {
        <<object>>
        +check(firstDayText, lastDayText, lottery, bookings, capacity: Int) Result
        +parseDay(text: String) LocalDate?
    }

    class LotteryDraw {
        <<object>>
        +drawWinners(entrantIds: List~String~, numWinners: Int, random: Random) List~String~
        +buildReservationId(lotteryId: String, entrantId: String) String
        +buildReservations(lottery: Lottery, winnerIds: List~String~, now: Long) List~Reservation~
    }

    class ReservationRepository {
        <<repository>>
        +runDrawIfDue(lottery: Lottery, now: Long, onResult, onFailure)
        +getReservationsForEntrant(entrantId: String, onResult, onFailure)
        +getReservationsForOwner(ownerId: String, onResult, onFailure)
        +confirm(reservation, campsiteId, startDate, endDate, name, email, phone, onSuccess, onFailure)
        +decline(reservationId: String, onSuccess, onFailure)
        +reject(reservation: Reservation, onSuccess, onFailure)
        +getBookingsForCampsite(campsiteId: String, onResult, onFailure)
        +updateStatus(reservationId: String, status: ReservationStatus, onSuccess, onFailure)
    }

    class AvailableDates {
        <<object>>
        +firstBookableDay(lottery: Lottery) LocalDate
        +lastBookableDay(lottery: Lottery) LocalDate
        +bookedDays(bookings: List~CampsiteBooking~, capacity: Int) Set~LocalDate~
        +freeRanges(lottery: Lottery, bookings: List~CampsiteBooking~, capacity: Int) List~Pair~
        +label(ranges: List~Pair~) String
        +problemWith(lottery, bookings, firstDay: LocalDate, lastDay: LocalDate, capacity: Int) String?
    }

    class BookedDates {
        <<object>>
        +forCampsite(reservations: List~Reservation~, campsiteId: String) List~Reservation~
        +label(booked: List~Reservation~) String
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
        +forTab(reservations: List~Reservation~, tab: OwnerReservationTab, now: Long) List~Reservation~
        +canReject(reservation: Reservation, now: Long) Boolean
    }

    class Lottery {
        <<data>>
    }

    Lottery "1" --> "0..numWinners" Reservation : draw creates
    Reservation --> ReservationStatus
    Reservation "1" --> "0..*" CampsiteBooking : one per night of a confirmed stay
    ReservationRepository --> BookingNights : nights to book / free
    BookingNights --> CampsiteBooking : builds
    PickDatesForm --> AvailableDates : checks the picked days
    LotteryDraw --> Lottery
    LotteryDraw --> Reservation : builds
    ReservationRepository --> LotteryDraw : runs the draw
    ReservationRepository "1" --> "0..*" Reservation : saves / loads
    AvailableDates --> Lottery : booking period
    AvailableDates --> CampsiteBooking : days taken
    BookedDates --> Reservation
    OwnerReservationTabs --> Reservation
    OwnerReservationTabs --> OwnerReservationTab : returns
```

---

## 3. Notifications (Project Part 4)

**User stories:** US 01.03.01, 01.03.02, 01.05.01, 01.07.02, 01.10.01, 02.08.01, 02.10.01, 02.10.02, 02.12.01, 03.08.01, 03.12.01

Notifications are in-app messages stored in a top-level `notifications` collection, one document per recipient. `NotificationRepository` is the only class that reads or writes them. Before sending, it checks each recipient's opt-out choice (`notificationPrefs/{fid}`, US 01.10.01) and skips anyone who turned notifications off. `DrawNotifications` builds the win and lose messages for a draw, `RejectionNotice` builds the message an entrant gets when an owner rejects their reservation, and `NotificationLogs` prepares the admin's log of every notification sent.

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
        LOTTERY_WON
        LOTTERY_LOST
        WAITLIST_MESSAGE
        RESERVATION_CONFIRMED
        RESERVATION_CANCELLED
        OWNER_MESSAGE
    }

    class DrawNotifications {
        <<object>>
        +buildId(lotteryId: String, entrantId: String) String
        +build(lottery: Lottery, entrantIds: List~String~, winnerIds: List~String~, optedOut: Set~String~, now: Long) List~AppNotification~
    }

    class RejectionNotice {
        <<object>>
        +build(reservation: Reservation, campsiteName: String?, now: Long) AppNotification
    }

    class NotificationLogs {
        <<object>>
        +newestFirst(notifications: List~AppNotification~) List~AppNotification~
        +nameFor(fid: String, names: Map) String
        +typeLabel(type: NotificationType) String
    }

    class NotificationSettingsRepository {
        <<repository>>
        +loadPreference(uid: String, onSuccess, onFailure)
        +savePreference(uid: String, enabled: Boolean, onSuccess, onFailure)
    }

    class NotificationRepository {
        <<repository>>
        +isEnabled(fid: String, onResult, onFailure)
        +setEnabled(fid: String, enabled: Boolean, onSuccess, onFailure)
        +getOptedOut(fids: List~String~, onResult, onFailure)
        +send(notifications: List~AppNotification~, onResult, onFailure)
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
    RejectionNotice --> AppNotification : builds
    NotificationLogs --> AppNotification : sorts / labels
    NotificationRepository "1" --> "0..*" AppNotification : sends / loads
```

---

## 4. Campsites and users

**User stories:** US 01.01.01 to 01.01.05, 01.07.03, 01.08.01, 01.09.01, 01.11.01, 02.01.01 to 02.01.04, 02.03.01, 03.01.01, 03.02.01, 03.04.01, 03.05.01, 03.11.01

A `Campsite` is checked by `CampsiteValidator` (every `CampsiteRule`) before `CampsiteRepository` saves it. `CampsiteFilter` applies the entrant's search filters. Users are signed in by their device (`Authenticator`) and stored as a `UserProfile`, which can hold more than one role. `AppPolicy` holds the app's policy text shown to entrants, as a list of `PolicySection`s.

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
        +tags: List~String~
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
        +validate(campsite: Campsite) List~String~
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
        +apply(campsites, filters, lotteries) List~Campsite~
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
        +roles: List~String~
        +authUid: String
        +registrationComplete: Boolean
    }

    class UserRepository {
        <<repository>>
        +profiles: List~UserProfile~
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

    class AppPolicy {
        <<object>>
        +sections: List~PolicySection~
    }

    class PolicySection {
        <<data>>
        +title: String
        +body: String
    }

    CampsiteNameRule ..|> CampsiteRule
    CampsiteLocationRule ..|> CampsiteRule
    MaxOccupancyRule ..|> CampsiteRule
    CampsiteValidator "1" --> "3" CampsiteRule : runs
    CampsiteRepository --> CampsiteValidator : validates before saving
    CampsiteRepository "1" --> "0..*" Campsite : saves / loads
    CampsiteFilter --> EntrantFilters
    CampsiteFilter --> Campsite
    UserProfile "1" --> "0..*" Campsite : owns (ownerId)
    Authenticator --> UserProfile : finds by device
    UserRepository "1" --> "0..*" UserProfile : saves / loads
    ProfileDeletionCoordinator --> UserRepository
    AppPolicy "1" --> "1..*" PolicySection
```

---

## 5. Multi-owner lotteries (Project Part 4)

**User stories:** US 02.04.02, 02.04.08

A lottery can hold more than one campsite. An owner can add their own campsites on the lottery form, and invite another owner's campsite with a `LotteryInvite`. `InviteChecker` decides which campsites can still be invited. When the invited owner accepts, `LotteryInviteRepository` marks the invite `ACCEPTED` and adds the campsite to the lottery in one batch.

```mermaid
classDiagram
    direction TB

    class LotteryInvite {
        <<data>>
        +id: String
        +lotteryId: String
        +fromOwnerId: String
        +toOwnerId: String
        +campsiteId: String
        +campsiteName: String
        +registrationStart: Long
        +registrationEnd: Long
        +status: InviteStatus
        +createdAt: Long
    }

    class InviteStatus {
        <<enumeration>>
        PENDING
        ACCEPTED
        DECLINED
    }

    class InviteChecker {
        <<object>>
        +canInvite(campsite: Campsite, lottery: Lottery) Boolean
        +invitable(campsites: List~Campsite~, lottery: Lottery, search: String) List~Campsite~
    }

    class LotteryInviteRepository {
        <<repository>>
        +sendInvite(campsite: Campsite, lottery: Lottery, callback: DoneCallback)
        +getPendingInvites(ownerId: String, callback: ListCallback)
        +acceptInvite(invite: LotteryInvite, callback: DoneCallback)
        +declineInvite(invite: LotteryInvite, callback: DoneCallback)
    }

    class Lottery {
        <<data>>
    }

    class Campsite {
        <<data>>
    }

    LotteryInvite --> InviteStatus
    LotteryInvite --> Lottery : invites into
    LotteryInvite --> Campsite : invited campsite
    InviteChecker --> Lottery
    InviteChecker --> Campsite
    LotteryInviteRepository "1" --> "0..*" LotteryInvite : sends / loads
    LotteryInviteRepository --> Lottery : adds campsite on accept
    Lottery "1" --> "1..*" Campsite : campsiteIds
```

---

## 6. Reviews and photos (Project Part 4)

**User stories:** US 01.13.01, 01.13.02, 02.01.02, 02.01.03, 03.03.01, 03.06.01

Entrants who have stayed at a campsite can rate and review it. `ReviewRepository` checks they had a confirmed stay that has ended, validates the review with `ReviewValidator`, and saves it in the same transaction that updates the campsite's rating totals (`ReviewCalculator`), so totals never drift. Campsite photos are stored as `CampsiteImage` documents through `ImageRepository`; owners add and remove their own, and admins can browse and delete any.

```mermaid
classDiagram
    direction TB

    class Review {
        <<data>>
        +campsiteId: String
        +entrantId: String
        +entrantName: String
        +rating: Int?
        +comment: String
        +postedAt: Long
    }

    class ReviewValidator {
        <<object>>
        +validate(review: Review) List~String~
    }

    class ReviewCalculator {
        <<object>>
        +update(campsite: Campsite, oldRating: Int?, newRating: Int?) Campsite
    }

    class ReviewRepository {
        <<repository>>
        +getAllReviews(campsiteId: String, callback: LoadAllCallback)
        +getReview(campsiteId: String, entrantId: String, callback: LoadCallback)
        +saveReview(review: Review, callback: SaveCallback)
        +checkCanReview(campsiteId: String, entrantId: String, callback: EligibilityCallback)
        +getReviewsByEntrant(entrantId: String, callback: LoadUserReviewsCallback)
    }

    class CampsiteImage {
        <<data>>
        +id: String
        +campsiteId: String
        +ownerId: String
        +data: String
        +createdAt: Long
    }

    class ImageRepository {
        <<repository>>
        +addImage(image: CampsiteImage, callback: SaveCallback)
        +getImagesForCampsite(campsiteId: String, callback: ListCallback)
        +getAllImages(callback: ListCallback)
        +deleteImage(imageId: String, callback: DeleteCallback)
    }

    class Campsite {
        <<data>>
    }

    class ReservationRepository {
        <<repository>>
    }

    Campsite "1" --> "0..*" Review : reviews subcollection
    Campsite "1" --> "0..*" CampsiteImage : photos
    ReviewRepository --> ReviewValidator : validates before saving
    ReviewRepository --> ReviewCalculator : updates rating totals
    ReviewRepository --> ReservationRepository : checks for a past stay
    ReviewRepository "1" --> "0..*" Review : saves / loads
    ImageRepository "1" --> "0..*" CampsiteImage : saves / loads / deletes
```

---

## Keeping this page up to date

When you add or change a model class, update the diagram for its area in the same week:

1. Click **Edit** on this page.
2. Find the area's `mermaid` block and add the class, its fields and its public functions, using the same format as the classes around it.
3. Add a relationship line if it uses or holds another class.
4. Check the preview draws before saving. A typo makes GitHub show the raw text instead of the diagram.

Diagrams written with help from Claude, see LLM.md.
