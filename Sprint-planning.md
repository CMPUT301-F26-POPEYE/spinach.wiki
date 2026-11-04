<html><head></head><body><p>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )</p>
<h1>Sprint Planning: Owner stories for the half-way checkpoint</h1>
<p>Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Progress is tracked in <a href="https://claude.ai/chat/Roadmap">Roadmap</a>. Each person updates the Status column of their own rows.</p>
<p><strong>Week 0 (26 to 30 October):</strong> planning meeting, Android project, Firebase, Campsite class. No story finished yet.</p>
<p><strong>Time estimates:</strong> 1 story point is about half a working day (0.5 days), so 15 points is about 7.5 working days. Stories marked "proposed" are not confirmed by the team yet.</p>
<h2>Progress (updated 4 November)</h2>

Person | Points planned | Points done | Notes
-- | -- | -- | --
Ali | 15 |   | Update your own rows
Talha | 15 |   | Update your own rows
Aarish | 15 | 5 | US 02.07.01, US 02.07.02 and US 02.06.01 implemented and pushed, pull request #61 waiting for review


<h2>Notes</h2>
<ul>
<li><strong>Order matters:</strong> The Lottery class (US 02.04.01) has to be merged before Aarish starts US 02.09.01, US 02.04.02 and US 02.04.07. If it isn't started, Aarish creates the class with the shared fields (campsite IDs, waitlist, waitlist capacity, winner count and the registration and booking dates) so Talha can build the rest on top of it.</li>
<li><strong>Lottery fields:</strong> US 02.04.02 and US 02.04.07 add fields to the Lottery class. Talha and Aarish agree on them before either codes.</li>
<li><strong>Reservation fields:</strong> Reservations are created by the entrant stories (US 01.04.x). The entrant team creates them with the fields in the Reservation class, including <code>ownerId</code>, <code>campsiteName</code> and <code>dates</code>.</li>
<li><strong>Notifications last:</strong> US 02.10.01 is the highest risk story and comes after the rest of Aarish's stories. It needs push delivery and must respect the entrant opt-out (US 01.10.01).</li>
<li><strong>Risks:</strong> US 02.05.01 needs a scheduled trigger when registration closes and a fair random draw.</li>
<li><strong>Checkpoint date:</strong> check it against the end of week 2 (13 November). If it is earlier, some stories need to move to the later sprint.</li>
<li><strong>Not covered:</strong> Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.</li>
</ul></body></html>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )

# Sprint Planning: Owner stories for the half-way checkpoint

Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Progress is tracked in [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap). Each person updates the Status column of their own rows.

**Week 0 (26 to 30 October):** planning meeting, Android project, Firebase, Campsite class. No story finished yet.

**Time estimates:** 1 story point is about half a working day (0.5 days), so 15 points is about 7.5 working days. Stories marked "proposed" are not confirmed by the team yet.

## Progress (updated 4 November)

| Person | Points planned | Points done | Notes |
| :--- | :---: | :---: | :--- |
| Ali | 15 | | Update your own rows |
| Talha | 15 | | Update your own rows |
| Aarish | 15 | 5 | US 02.07.01, US 02.07.02 and US 02.06.01 implemented and pushed, pull request #61 waiting for review |

| Person | Week 1 (4 to 6 Nov) | Week 2 (9 to 13 Nov) | Total |
| :--- | :--- | :--- | :--- |
| Ali | 5 points, 2.5 days | 10 points, 5 days | 15 points, 7.5 days |
| Talha | 6 points, 3 days | 9 points, 4.5 days | 15 points, 7.5 days |
| Aarish | 5 points, 2.5 days | 10 points, 5 days | 15 points, 7.5 days |

## Ali: campsite management

| Week | Story | What | Pts | Est. days | Risk | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | US 02.01.01 | Register a campsite (includes connecting Campsite to Firestore) | 2 | 1 | Low | |
| 1 | US 02.01.04 | View my campsite details | 1 | 0.5 | Low | |
| 1 | US 02.01.03 | Update campsite details | 2 | 1 | Low | |
| 2 | US 02.03.01 | List my campsites (proposed) | 2 | 1 | Low | |
| 2 | US 02.01.02 | Enter details: name, location, description, max occupancy, map location, image, tags | 5 | 2.5 | Medium | |
| 2 | US 02.02.01 | Generate unique QR code for a campsite (proposed) | 3 | 1.5 | Medium | |
| | | **Total** | **15** | **7.5** | | |

## Talha: lottery setup and draw

| Week | Story | What | Pts | Est. days | Risk | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | US 02.04.01 | Create a campsite lottery (includes the Lottery class) | 3 | 1.5 | Medium | |
| 1 | US 02.04.03 | Set registration period | 2 | 1 | Low | |
| 1 | US 02.04.05 | Set number of lottery winners | 1 | 0.5 | Low | |
| 2 | US 02.04.04 | Set booking period | 2 | 1 | Low | |
| 2 | US 02.05.01 | Automatically draw lottery winners | 5 | 2.5 | High | |
| 2 | US 02.04.06 | Update my lottery listing (proposed) | 2 | 1 | Medium | |
| | | **Total** | **15** | **7.5** | | |

## Aarish: reservations, waitlist, notifications

| Week | Story | What | Pts | Est. days | Risk | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | US 02.07.01 | View active reservations (includes the Reservation class) | 2 | 1 | Low | Done 4 Nov, PR #61 |
| 1 | US 02.07.02 | View past reservations | 1 | 0.5 | Low | Done 4 Nov, PR #61 |
| 1 | US 02.06.01 | View currently booked dates | 2 | 1 | Low | Done 4 Nov, PR #61 |
| 2 | US 02.09.01 | View entrants on my lottery waitlist | 2 | 1 | Low | Waiting for the Lottery class |
| 2 | US 02.04.02 | List multiple campsites in one lottery (proposed) | 3 | 1.5 | Medium | Waiting for the Lottery class |
| 2 | US 02.04.07 | Optional waitlist capacity (proposed) | 2 | 1 | Low | Waiting for the Lottery class |
| 2 | US 02.10.01 | Send notifications to waitlisted entrants (includes the Notification class, done last) | 3 | 1.5 | High | |
| | | **Total** | **15** | **7.5** | | |

## Not in the half-way checkpoint (9 points, later sprint)

| Story | What | Pts | Est. days | Risk |
| :--- | :--- | :---: | :---: | :---: |
| US 02.07.03 | View cancelled reservations | 1 | 0.5 | Low |
| US 02.08.01 | Reject a reservation | 2 | 1 | Medium |
| US 02.10.02 | View all notifications I have sent | 1 | 0.5 | Low |
| US 02.11.01 | Entrants confirm they read campsite rules before reserving | 2 | 1 | Low |
| US 02.12.01 | Message a user reserving my campsite | 3 | 1.5 | Medium |

## Notes

- **Order matters:** The Lottery class (US 02.04.01) has to be merged before Aarish starts US 02.09.01, US 02.04.02 and US 02.04.07. If it isn't started, Aarish creates the class with the shared fields (campsite IDs, waitlist, waitlist capacity, winner count and the registration and booking dates) so Talha can build the rest on top of it.
- **Lottery fields:** US 02.04.02 and US 02.04.07 add fields to the Lottery class. Talha and Aarish agree on them before either codes.
- **Reservation fields:** Reservations are created by the entrant stories (US 01.04.x). The entrant team creates them with the fields in the Reservation class, including `ownerId`, `campsiteName` and `dates`.
- **Notifications last:** US 02.10.01 is the highest risk story and comes after the rest of Aarish's stories. It needs push delivery and must respect the entrant opt-out (US 01.10.01).
- **Risks:** US 02.05.01 needs a scheduled trigger when registration closes and a fair random draw.
- **Checkpoint date:** check it against the end of week 2 (13 November). If it is earlier, some stories need to move to the later sprint.
- **Not covered:** Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.