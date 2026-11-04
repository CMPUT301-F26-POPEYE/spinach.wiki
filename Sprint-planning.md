<html><head></head><body><p>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )</p>
<h1>Sprint Planning: Owner stories for the half-way checkpoint</h1>
<p>Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Stories marked "Claimed" were taken by Talha and Ali. Stories marked "Proposed", and Aarish's column, need the team's confirmation. Progress is tracked in <a href="https://claude.ai/chat/Roadmap">Roadmap</a>.</p>
<h2>Summary</h2>

Week | Dates | Story points finished | What happened
-- | -- | -- | --
0 | 26 to 30 October | 0 of 45 | Planning meeting, Android project, Firebase, Campsite class
1 | 2 to 6 November | in progress | Sprint plan posted, owner stories being built


<h2>Notes</h2>
<ul>
<li><strong>Risks:</strong> US 02.05.01 needs a scheduled trigger that runs when registration closes and a fair random draw. US 02.10.01 needs push delivery and must respect the entrant opt-out (US 01.10.01).</li>
<li><strong>Dependency between B and C:</strong> US 02.04.02 and US 02.04.07 change the Lottery class that Talha creates in US 02.04.01. Agree on the Lottery fields (campsite IDs list, waitlist capacity) before either of you codes.</li>
<li><strong>Cross-team dependency:</strong> Reservations in column C are created by the entrant stories (US 01.04.x), so the entrant team and column C need to agree on the Reservation fields early.</li>
<li><strong>Not covered:</strong> Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.</li>
</ul></body></html>Meeting - 1hr ( present: Ali, Anas, Talha, Aarish, Arnav, Karim )

# Sprint Planning: Owner stories for the half-way checkpoint

Team of 6, 15 story points each. Owner stories (US 02.xx.xx): Ali, Aarish, Talha. Entrant stories: Anas, Karim, Arnav. Stories marked "Claimed" were taken by Talha and Ali. Stories marked "Proposed", and Aarish's column, need the team's confirmation. Progress is tracked in [[Roadmap](https://claude.ai/chat/Roadmap)](Roadmap).

## Summary

| Week | Dates | Story points finished | What happened |
| :--- | :--- | :---: | :--- |
| 0 | 26 to 30 October | 0 of 45 | Planning meeting, Android project, Firebase, Campsite class |
| 1 | 2 to 6 November | in progress | Sprint plan posted, owner stories being built |

No story is finished end to end yet. Week 0 produced groundwork, not working screens.

## Week 0 (26 to 30 October): done

Taken from the commit history of the repo and the wiki.

| Date | Who (GitHub) | What | Commit |
| :--- | :--- | :--- | :--- |
| 27 Oct | nou360 | Sprint planning meeting. Created the Meetings and Sprint planning wiki pages, with the 15 points each rule and the to-do list | wiki: 3075245, 8fcc424, d03da71, 3350423 |
| 29 Oct | Ali (Chaudhry Ali Aftab) | Added the Android Studio project to the repo | f505803 |
| 29 Oct | Ali | Added Firebase to the project (google-services plugin, Firestore dependency) | c04b494 |
| 29 Oct | Ali | Campsite class: fields, average rating, update details, add review. Groundwork for US 02.01.01 to 02.01.04. It has no screens, no Firestore reads or writes, and no tests yet | c5d4386 |

Done before week 0, for context: user stories added to the repo (18 Oct, anaszees-cmd), CRC cards (19 Oct, MTN2006), UI mockups (20 Oct, meltingiceualberta), storyboard (20 Oct, aarishnaiyer).

## Week 1 (2 to 6 November): in progress

Done so far this week: sprint plan and story assignments posted to the wiki (3 Nov, aarishnaiyer). No new commits in the repo yet.

### A. Campsite management (Ali): 15 points

| Story | What | Pts | Risk | CRC classes | Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| US 02.01.01 | Register a campsite | 2 | Low | Campsite, User | Claimed |
| US 02.01.02 | Enter details: name, location, description, max occupancy, map location, image, tags | 5 | Medium | Campsite | Claimed |
| US 02.01.03 | Update campsite details | 2 | Low | Campsite | Claimed |
| US 02.01.04 | View my campsite details | 1 | Low | Campsite | Claimed |
| US 02.03.01 | List my campsites | 2 | Low | Campsite, User | Proposed, brings Ali to 15 |
| US 02.02.01 | Generate unique QR code for a campsite | 3 | Medium | Campsite, QRCodeService | Proposed, brings Ali to 15 |

Suggested order: connect Campsite to Firestore, then 02.01.01, 02.01.04, 02.01.03, 02.03.01, then 02.01.02 (image upload and map are the slow part), then 02.02.01.

### B. Lottery setup and draw (Talha): 15 points

| Story | What | Pts | Risk | CRC classes | Status |
| :--- | :--- | :---: | :---: | :--- | :--- |
| US 02.04.01 | Create a campsite lottery | 3 | Medium | Lottery, Campsite | Claimed |
| US 02.04.03 | Set registration period | 2 | Low | Lottery | Claimed |
| US 02.04.04 | Set booking period | 2 | Low | Lottery | Claimed |
| US 02.04.05 | Set number of lottery winners | 1 | Low | Lottery | Claimed |
| US 02.05.01 | Automatically draw lottery winners | 5 | High | Lottery, NotificationService | Claimed |
| US 02.04.06 | Update my lottery listing | 2 | Medium | Lottery | Proposed, brings Talha to 15 |

Suggested order: Lottery class first (others depend on it), then 02.04.01, 02.04.03, 02.04.04, 02.04.05, then 02.05.01, then 02.04.06.

### C. Waitlist, notifications, reservations (Aarish, proposed): 15 points

| Story | What | Pts | Risk | CRC classes |
| :--- | :--- | :---: | :---: | :--- |
| US 02.04.02 | List multiple campsites in one lottery | 3 | Medium | Lottery, Campsite |
| US 02.04.07 | Optional waitlist capacity | 2 | Low | Lottery |
| US 02.09.01 | View entrants on my lottery waitlist | 2 | Low | Lottery, User |
| US 02.10.01 | Send notifications to waitlisted entrants | 3 | High | NotificationService, Notification |
| US 02.07.01 | View active reservations | 2 | Low | Reservation |
| US 02.07.02 | View past reservations | 1 | Low | Reservation |
| US 02.06.01 | View currently booked dates | 2 | Low | Reservation, Campsite |

Suggested order: Reservation class with the entrant team, then 02.07.01, 02.07.02, 02.06.01. Then 02.09.01, 02.04.02 and 02.04.07 once Talha's Lottery class is merged. 02.10.01 last, because it needs the notification setup.

## Not in the half-way checkpoint (9 points, later sprint)

| Story | What | Pts | Risk |
| :--- | :--- | :---: | :---: |
| US 02.07.03 | View cancelled reservations | 1 | Low |
| US 02.08.01 | Reject a reservation | 2 | Medium |
| US 02.10.02 | View all notifications I have sent | 1 | Low |
| US 02.11.01 | Entrants confirm they read campsite rules before reserving | 2 | Low |
| US 02.12.01 | Message a user reserving my campsite | 3 | Medium |

## Notes

- **Risks:** US 02.05.01 needs a scheduled trigger that runs when registration closes and a fair random draw. US 02.10.01 needs push delivery and must respect the entrant opt-out (US 01.10.01).
- **Dependency between B and C:** US 02.04.02 and US 02.04.07 change the Lottery class that Talha creates in US 02.04.01. Agree on the Lottery fields (campsite IDs list, waitlist capacity) before either of you codes.
- **Cross-team dependency:** Reservations in column C are created by the entrant stories (US 01.04.x), so the entrant team and column C need to agree on the Reservation fields early.
- **Not covered:** Admin stories (US 03.xx.xx) are not assigned in the wiki, so they are not in this page.