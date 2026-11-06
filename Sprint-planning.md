<html><head></head><body><p>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )</p>
<h1>Sprint Planning: Owner stories for the half-way checkpoint</h1>
<p>Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Progress is tracked in <a href="https://claude.ai/chat/Roadmap">Roadmap</a>. Each person updates the Status column of their own rows.</p>
<p><strong>Week 0 (26 to 30 October):</strong> planning meeting, Android project, Firebase, Campsite class. No story finished yet.</p>
<p><strong>Time estimates:</strong> 1 story point is about half a working day (0.5 days), so 15 points is about 7.5 working days. Stories marked "proposed" are not confirmed by the team yet.</p>
<h2>Progress (updated 5 November)</h2>

Person | Points planned | Points done | Notes
-- | -- | -- | --
Ali | 15 | 19  | US 02.01.01,US 02.01.02,US 02.01.03( need a QR code generator),US 02.03.01
Talha | 15 | 15| US 02.04.01, 02.04.03, 02.04.04, 02.04.05 implimented, integration with Ui is also implimented, didnt create pull request becaue files already in main through owner-lottery-ui. work on 0.2.05.01 finished, the lottery automatically draws when the app is restarted |
Aarish | 15 | 15 | US 02.07.01, 02.07.02 and 02.06.01 merged (PR #61). US 02.09.01, 02.04.02, 02.04.07 and 02.10.01 implemented, unit tested and pushed on branch owner-lottery-ui. Pull request opens once Talha's Lottery branch is merged|
Anas | 20 | 5 | Completed class User and added UserRepository to work on in my own branch. User was to make sure the object was created for users who sign up on the app|


<h2>Notes</h2>
<ul>
<li><strong>Lottery fields:</strong> US 02.04.02 and US 02.04.07 added two fields to Talha's Lottery class: <code>campsiteIds</code> (list of campsites) and <code>waitlistCapacity</code> (empty means no limit). <code>campsiteId</code> is kept as the first campsite so existing code and tests still work. They also change <code>LotteryRepository.create</code> and <code>CreateLotteryScreen</code>, so Talha needs to review them.</li>
<li><strong>Merge order:</strong> The owner-lottery-ui branch is built on Talha's branch. Talha's pull request merges first, then Aarish merges main into owner-lottery-ui and opens the pull request.</li>
<li><strong>Reservation fields:</strong> Reservations are created by the entrant stories (US 01.04.x). The entrant team creates them with the fields in the Reservation class, including <code>ownerId</code>, <code>campsiteName</code> and <code>dates</code>.</li>
<li><strong>Notifications:</strong> US 02.10.01 writes one Firestore document per waitlisted entrant to a <code>notifications</code> collection, which the entrant app reads. It is not push delivery, since push needs a server. It skips entrants whose user document has <code>notificationsEnabled</code> set to false (US 01.10.01). Entrant IDs in the waitlist must match the ID of their user document.</li>
<li><strong>Still to do for Aarish:</strong> owner screens restyled to match the UI mockups, entrant names on the waitlist screen, and a test run on the emulator against Firestore.</li>
<li><strong>Risks:</strong> US 02.05.01 needs a scheduled trigger when registration closes and a fair random draw.</li>
<li><strong>Checkpoint date:</strong> check it against the end of week 2 (13 November). If it is earlier, some stories need to move to the later sprint.</li>
<li><strong>Not covered:</strong> Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.</li>
</ul></body></html>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )

# Sprint Planning: Owner stories for the half-way checkpoint

Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Progress is tracked in [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap). Each person updates the Status column of their own rows.

**Week 0 (26 to 30 October):** planning meeting, Android project, Firebase, Campsite class. No story finished yet.

**Time estimates:** 1 story point is about half a working day (0.5 days), so 15 points is about 7.5 working days. Stories marked "proposed" are not confirmed by the team yet.

## Progress (updated 6 November)

| Person | Points planned | Points done | Notes |
| :--- | :---: | :---: | :--- |
| Ali | 15 | | Update your own rows |
| Talha | 15 | | US 02.04.01, 02.04.03, 02.04.04, 02.04.05 implimented, integration with Ui is also implimented |
| Aarish | 15 | 15 | US 02.07.01, 02.07.02 and 02.06.01 merged (PR #61). US 02.09.01, 02.04.02, 02.04.07 and 02.10.01 implemented, unit tested and pushed on branch owner-lottery-ui. Pull request opens once Talha's Lottery branch is merged |
Anas | 20 | 20 | Finished the Account implementation and with that the remaining US that were assigned to me. Accounts are now made, stored in firebase and can now log in too. A user login screen and profile options screen were made too. |

| Person | Week 1 (4 to 6 Nov) | Week 2 (9 to 13 Nov) | Total |
| :--- | :--- | :--- | :--- |
| Ali | 5 points, 2.5 days | 10 points, 5 days | 15 points, 7.5 days |
| Talha | 6 points, 3 days | 9 points, 4.5 days | 15 points, 7.5 days |
| Aarish | 5 points, 2.5 days | 10 points, 5 days | 15 points, 7.5 days |
| Anas |5 points, 3 days | 15 points, 5 days | 20 points, 8 days |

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
| 1 | US 02.07.01 | View active reservations (includes the Reservation class) | 2 | 1 | Low | Done 4 Nov, PR #61 merged |
| 1 | US 02.07.02 | View past reservations | 1 | 0.5 | Low | Done 4 Nov, PR #61 merged |
| 1 | US 02.06.01 | View currently booked dates | 2 | 1 | Low | Done 4 Nov, PR #61 merged |
| 2 | US 02.09.01 | View entrants on my lottery waitlist | 2 | 1 | Low | Done 5 Nov, branch owner-lottery-ui |
| 2 | US 02.04.02 | List multiple campsites in one lottery (proposed) | 3 | 1.5 | Medium | Done 5 Nov, branch owner-lottery-ui |
| 2 | US 02.04.07 | Optional waitlist capacity (proposed) | 2 | 1 | Low | Done 5 Nov, branch owner-lottery-ui |
| 2 | US 02.10.01 | Send notifications to waitlisted entrants (includes the Notification class, done last) | 3 | 1.5 | High | Done 5 Nov, branch owner-lottery-ui |
| | | **Total** | **15** | **7.5** | | |

## Anas: User, UserRepository, Accounts & Account details
| Week | Story | What | Pts | Est. days | Risk | Status |
| :--- | :--- | :--- | :---: | :---: | :---: | :--- |
| 1 | US 1.07.03 | Edit user details | 5 | 1.5 | Medium | Completed Nov 2, Verified and closed Nov 6. |
| 1 | User, UserRepository| Implement Backend for User | - | 1.5 | Medium | Completed Nov 2, Tested and verified Nov 6.|
| 2 | US 1.08.01 | Delete user records from Firebase | 5 | 1 | High | Completed Nov 5, Tested and closed Nov 6 |
| 2 | US 1.09.01 | Login via device ID, without needing username/pw | 5 | 1 | High | Completed Nov 5, Tested and closed Nov 6.|
| 2 | US 1.10.01 | opt out of notifications | 3 | 0.5 | Low | Completed Nov 5, Tested in Nov 5, closed nov 6. |
| 2 | US 3.11.01 | Admin can act as entrant/owner | 5 | 0.5 | Medium | Completed Nov 5, Tested n closed nov 6 |
| 2 | UserScreen, Login and profile screen | UI for login, profile options | - | 1 | Low | Completed n tested, nov 6. | 
| | | **Total** | **23** | **7**| | |

## Not in the half-way checkpoint (9 points, later sprint)

| Story | What | Pts | Est. days | Risk |
| :--- | :--- | :---: | :---: | :---: |
| US 02.07.03 | View cancelled reservations | 1 | 0.5 | Low |
| US 02.08.01 | Reject a reservation | 2 | 1 | Medium |
| US 02.10.02 | View all notifications I have sent | 1 | 0.5 | Low |
| US 02.11.01 | Entrants confirm they read campsite rules before reserving | 2 | 1 | Low |
| US 02.12.01 | Message a user reserving my campsite | 3 | 1.5 | Medium |

## Notes

- **Lottery fields:** US 02.04.02 and US 02.04.07 added two fields to Talha's Lottery class: `campsiteIds` (list of campsites) and `waitlistCapacity` (empty means no limit). `campsiteId` is kept as the first campsite so existing code and tests still work. They also change `LotteryRepository.create` and `CreateLotteryScreen`, so Talha needs to review them.
- **Merge order:** The owner-lottery-ui branch is built on Talha's branch. Talha's pull request merges first, then Aarish merges main into owner-lottery-ui and opens the pull request.
- **Reservation fields:** Reservations are created by the entrant stories (US 01.04.x). The entrant team creates them with the fields in the Reservation class, including `ownerId`, `campsiteName` and `dates`.
- **Notifications:** US 02.10.01 writes one Firestore document per waitlisted entrant to a `notifications` collection, which the entrant app reads. It is not push delivery, since push needs a server. It skips entrants whose user document has `notificationsEnabled` set to false (US 01.10.01). Entrant IDs in the waitlist must match the ID of their user document.
- **Still to do for Aarish:** owner screens restyled to match the UI mockups, entrant names on the waitlist screen, and a test run on the emulator against Firestore.
- **Risks:** US 02.05.01 needs a scheduled trigger when registration closes and a fair random draw.
- **Checkpoint date:** check it against the end of week 2 (13 November). If it is earlier, some stories need to move to the later sprint.
- **Not covered:** Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.