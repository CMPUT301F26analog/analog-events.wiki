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