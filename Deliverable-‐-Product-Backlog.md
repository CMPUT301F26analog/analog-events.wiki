Role 1: Entrant user stories + some admin stories

**Story points** are basically how much effort a story takes, so how much work it is, how complex it is, and how much we're unsure about. We're using Fibonacci numbers 1, 2, 3, 5, 8, 1 is a tiny change and 8 is a big change.

**Risk** is based on the levels from lecture. High means it'll cause big problems if it's not done first or if it breaks, medium means it'll cause some problems, and low means only minor problems.

**Halfway** shows which stories we're planning to have working by Project Part 3, the half-way checkpoint. Anything marked No is planned for Part 4, the final checkpoint.

## Entrant

| ID | User Story | Points | Risk | Halfway |
|---|---|---|---|---|
| US 01.01.01 | As an entrant, I want to search for campsites. | 3 | High | Yes |
| US 01.01.02 | As an entrant, I want to filter campsites by location, date, and number of guests. | 5 | Medium | No |
| US 01.01.03 | As an entrant, I want to see a list of campsites based on my filters. | 2 | High | Yes |
| US 01.01.04 | As an entrant, I want to see campsite summary information including name, location, maximum occupancy, and rating. | 1 | Medium | Yes |
| US 01.01.05 | As an entrant, I want to see details of a campsite. | 2 | High | Yes |
| US 01.01.06 | As an entrant, I want to join an active lottery from the campsite details screen. | 2 | High | Yes |
| US 01.02.01 | As an entrant, I want to join the waiting list for a campsite lottery. | 3 | High | Yes |
| US 01.02.02 | As an entrant, I want to leave the waiting list for a campsite lottery. | 2 | Medium | Yes |
| US 01.03.01 | As an entrant, I want to receive a notification when I win the campsite lottery. | 5 | High | No |
| US 01.03.02 | As an entrant, I want to receive a notification when I lose the campsite lottery. | 3 | Medium | No |
| US 01.04.01 | As an entrant, if I win the lottery, I want to see available dates that I can reserve the campsite for. | 3 | High | No |
| US 01.04.02 | As an entrant, if I win a multiple campsite lottery, I want to choose which campsite to reserve and which dates I want. | 8 | Medium | No |
| US 01.04.03 | As an entrant, if I win the lottery, I want to decline a reservation if I changed my mind or if none of the remaining dates work for me. | 3 | Medium | No |
| US 01.05.01 | As an entrant, I want to receive confirmation of my campsite reservation. | 2 | Medium | No |
| US 01.05.02 | As an entrant, I want to receive reservation by notification or downloadable CSV. | 5 | Low | No |
| US 01.06.01 | As an entrant, I want to view a list of my active reservations. | 2 | Medium | No |
| US 01.06.02 | As an entrant, I want to view a list of my past reservations. | 2 | Low | No |
| US 01.07.01 | As an entrant, I want to cancel my campsite reservation. | 3 | Medium | No |
| US 01.07.02 | As an entrant, I want to receive confirmation of my campsite cancellation by notification or downloadable CSV. | 3 | Low | No |
| US 01.07.03 | As an entrant, I want to update my personal information, such as name, email, and phone number, on my profile. | 2 | Medium | Yes |
| US 01.08.01 | As an entrant, I want to delete my profile. | 3 | Medium | Yes |
| US 01.09.01 | As an entrant, I want to be identified by my device, so that I do not have to use a username and password. | 3 | High | Yes |
| US 01.10.01 | As an entrant, I want to opt out of receiving notifications. | 2 | Low | No |
| US 01.11.01 | As an entrant, I want to see the app policy and guidelines. | 1 | Low | No |
| US 01.12.01 | As an entrant, I want to view campsite details by scanning the promotional QR code. | 5 | Medium | No |
| US 01.13.01 | As an entrant, I want to give a rating for a campsite. | 3 | Low | No |

## Admin

| ID | User Story | Points | Risk | Halfway |
|---|---|---|---|---|
| US 03.01.01 | As an admin, I want to remove registered campsites. | 3 | Medium | No |
| US 03.02.01 | As an admin, I want to remove profiles. | 3 | Medium | No |
| US 03.03.01 | As an admin, I want to remove images. | 3 | Medium | No |
| US 03.04.01 | As an admin, I want to browse campsites. | 2 | Medium | No |
| US 03.05.01 | As an admin, I want to browse profiles. | 2 | Medium | No |

## Risk notes

**High risk**

These are the main things an entrant needs to use the app. If any of them break, the app basically doesn't work.
- Being identified by device (US 01.09.01)
- Searching and seeing the list of campsites (US 01.01.01, 01.01.03)
- Seeing campsite details (US 01.01.05)
- Joining a lottery or waiting list (US 01.01.06, 01.02.01)

**High but not in Part 3**

The win notification (US 01.03.01) and seeing available dates (US 01.04.01) are important, since winners need to know they won and pick their dates. But they can't work until the owner side lottery draw (US 02.05.01) is done, so they're planned for Part 4.

**Medium risk**

Things like filtering, leaving a waiting list, cancelling, and updating or deleting a profile. It's a problem if these are missing, but entrants can still use the main parts of the app.

QR scanning (US 01.12.01) is also medium, since entrants can still find a campsite by searching. It's 5 points though, because none of us have done QR scanning before.

**Low risk**

Ratings, the policy page, past reservations, CSV downloads, and opting out of notifications. If these are missing it's only a small issue.

**Admin stories**

All medium. The app still works for entrants and owners without them, but bad content would stay up.

## Halfway checkpoint reasoning

For Part 3 we're focusing on the main stuff an entrant needs, so getting identified by their device, searching and browsing campsites, seeing the details, joining or leaving a waiting list, and managing their profile. Things like notifications, reservations, QR scanning and the admin tools are pushed to Part 4, since most of them need the owner side lottery draw to be done first.

## AI use

Anthropic, Claude, “Risk notes”, 2026-10-10. I gave Claude rough notes off the top of my head, and it added the user story numbers and helped structure and reword the risk notes section. Claude also helped format the page into GitHub Markdown, like the tables and headings.

---
Role 2: Campsite-owner user stories + remaining admin stories

Same points, risk, and halfway definitions as above.

## Campsite Owner

| ID | User Story | Points | Risk | Halfway |
|---|---|---|---|---|
| US 02.01.01 | As a campsite owner, I want to register my campsite with the app. | 3 | High | Yes |
| US 02.01.02 | As a campsite owner, I want to provide campsite details including name, location, description (amenities), maximum occupancy, map location, optional image, and tags. | 5 | High | Yes |
| US 02.01.03 | As a campsite owner, I want to update details about my campsite. | 2 | Low | Yes |
| US 02.01.04 | As a campsite owner, I want to view details of my campsite. | 2 | Medium | Yes |
| US 02.02.01 | As a campsite owner, I want the system to generate a unique QR code that links to the campsite details. | 3 | Medium | No |
| US 02.03.01 | As a campsite owner, I want to view a list of my campsites. | 2 | Medium | Yes |
| US 02.04.01 | As a campsite owner, I want to list my campsite in a lottery for a certain period. | 5 | High | Yes |
| US 02.04.02 | As a campsite owner, I want be able to list multiple campsites in a lottery for a certain period. | 5 | Medium | No |
| US 02.04.03 | As a campsite owner, I want to set a registration period. | 2 | Medium | Yes |
| US 02.04.04 | As a campsite owner, I want to set a booking period. | 2 | Medium | Yes |
| US 02.04.05 | As a campsite owner, I want to set the number of lottery winners. | 1 | Medium | Yes |
| US 02.04.06 | As a campsite owner, I want to update my campsite lottery listing. | 3 | Low | No |
| US 02.04.07 | As a campsite owner, I want to optionally set a capacity for my lottery waitlist. | 2 | Low | No |
| US 02.05.01 | As a campsite owner, I want the system to automatically draw winners after the registration period ends. | 8 | High | No |
| US 02.06.01 | As a campsite owner, I want to view the currently booked dates for my campsite. | 3 | Medium | No |
| US 02.07.01 | As a campsite owner, I want to view a list of active reservations. | 2 | Low | No |
| US 02.07.02 | As a campsite owner, I want to view a list of past reservations. | 2 | Low | No |
| US 02.07.03 | As a campsite owner, I want to view a list of cancelled reservations. | 2 | Low | No |
| US 02.08.01 | As a campsite owner, I want to reject a reservation. | 3 | Medium | No |
| US 02.09.01 | As a campsite owner, I want to view a list of entrants who have joined the waitlist for my campsite lottery. | 2 | Low | Yes |
| US 02.10.01 | As a campsite owner, I want to send notifications to entrants who have joined the waitlist for my campsite lottery. | 5 | Medium | No |
| US 02.10.02 | As a campsite owner, I want to view a list of all notifications I have sent. | 2 | Low | No |
| US 02.11.01 | As a campsite owner, I want entrants to confirm that they have read the campsite rules and policies before confirming their reservation. | 2 | Low | No |
| US 02.12.01 | As a campsite owner, I want to message a user who is reserving my campsite. | 5 | Low | No |

## Admin (remaining)

| ID | User Story | Points | Risk | Halfway |
|---|---|---|---|---|
| US 03.06.01 | As an admin, I want to browse uploaded images so I can remove them if necessary. | 3 | Low | No |
| US 03.07.01 | As an admin, I want to remove campsite owners that violate app policy. | 3 | Medium | No |
| US 03.08.01 | As an admin, I want to review logs of all notifications. | 2 | Low | No |
| US 03.11.01 | As an admin, I should be able to be a campsite owner and/or entrant with my admin profile. | 3 | High | No |
| US 03.12.01 | As an admin, I want to review logs of all messages from campsite owners to entrants who reserved their campsite. | 2 | Low | No |

## Owner risk notes

**High risk**

Nothing else in the app works without these, so they need to be done first.
- Registering a campsite and giving its details (US 02.01.01, 02.01.02)
- Creating a lottery (US 02.04.01)
- The automatic draw (US 02.05.01). It's 8 points because something has to run the draw even when nobody has the app open, and we haven't decided how yet.

**Medium risk**

The lottery settings (US 02.04.03, 02.04.04, 02.04.05) and viewing campsites (US 02.01.04, 02.03.01). Other stories rely on them, but they're small. QR codes (US 02.02.01), booked dates (US 02.06.01), rejecting a reservation (US 02.08.01), multi-campsite lotteries (US 02.04.02), and waitlist notifications (US 02.10.01) are medium because other features depend on them, but the main flow still works without them.

**Low risk**

Reservation lists, editing details, waitlist capacity, rules confirmation, sent notification history, and messaging entrants. If these are missing it's only a small issue.

**Remaining admin stories**

Removing policy-violating owners (US 03.07.01) is medium, same as the other admin removal stories. Browsing images and reviewing logs (US 03.06.01, 03.08.01, 03.12.01) are low since they're read-only. Admin acting as owner or entrant (US 03.11.01) is high because it affects how we design user roles from the start, so we need to plan for it early even though it's built in Part 4.

## Owner halfway reasoning

For Part 3, an owner needs to be able to register a campsite, view and edit it, create a lottery with its registration period, booking period and number of winners, and see who joined the waitlist. That's the minimum needed for the entrant halfway stories (joining and leaving a waiting list) to work. The automatic draw, reservations, notifications, QR codes and messaging are pushed to Part 4.