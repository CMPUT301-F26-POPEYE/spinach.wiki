
CRC cards were updated with the help of ChatGPT, OpenAI, "CMPUT 301 Final CRC Cards Update", November 30, 2026.

## 1. Core Domain Models

### Class: User
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store user information including username, name, email, phone number, and profile image (US 01.07.03)<br>• Allow users to update or delete their profile information (US 01.07.03, US 01.08.01)<br>• Keep track of notification preferences and trusted devices (US 01.09.01, US 01.10.01)<br>• Support switching between Entrant, Owner, and Admin roles (US 03.11.01)<br>• Store text-size, high-contrast, and reduced-motion preferences (US 01.15.01) | • AccountRepository<br>• UserRepository<br>• DeviceAccountStore<br>• Notification<br>• AccessibilitySettings<br>• ProfileImage |

### Class: Campsite
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store campsite details including name, location, description, maximum occupancy, coordinates, tags, and images (US 02.01.02)<br>• Provide campsite summaries and detailed information (US 01.01.04, US 01.01.05)<br>• Allow campsite details to be updated and validated (US 02.01.03)<br>• Store the campsite owner's ID and promotional QR code (US 02.02.01, US 02.03.01)<br>• Keep track of ratings, reviews, and average rating (US 01.13.01, US 01.13.02) | • User<br>• CampsiteRepository<br>• Review<br>• QRCodeService<br>• Lottery<br>• Reservation |

### Class: Lottery
| Responsibilities | Collaborators |
| :--- | :--- |
| • Link a lottery to one or multiple campsites and their owners (US 02.04.01, US 02.04.02)<br>• Store registration dates, booking dates, winner count, and waitlist capacity (US 02.04.03–US 02.04.07)<br>• Keep track of entrants who are waiting, have won, have lost, or have declined (US 01.02.01, US 01.03.01, US 01.03.02, US 01.04.03)<br>• Check whether registration is open and whether winning entrants can reserve dates<br>• Randomly select winners after registration closes and prevent duplicate draws (US 02.05.01)<br>• Support shared lotteries where multiple owners can include their campsites | • Campsite<br>• User<br>• LotteryRepository<br>• EntrantLotteryRepository<br>• Reservation |

### Class: Reservation
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store reservation information including campsite, lottery, entrant, owner, and booking dates (US 01.04.01, US 01.04.02)<br>• Record whether the entrant accepted the campsite rules (US 02.11.01)<br>• Keep track of reservation status as Active, Cancelled, or Rejected (US 01.07.01, US 02.08.01)<br>• Store when the reservation was created<br>• Provide information needed to display active and past reservations (US 01.06.01, US 01.06.02) | • User<br>• Campsite<br>• Lottery<br>• ReservationRepository<br>• EntrantReservationRepository<br>• ExportService |

### Class: Review
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store numerical ratings and written reviews submitted by entrants (US 01.13.01, US 01.13.02)<br>• Link each review to its campsite and author<br>• Validate ratings before they are saved<br>• Store ratings and comments separately so admins can remove either one independently (US 03.09.01, US 03.10.01) | • Campsite<br>• User<br>• ReviewRepository<br>• AdminRepository |

### Class: CampsiteRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store rules and policies created by campsite owners (US 02.11.01)<br>• Keep track of the owner and when the rules were last updated<br>• Make campsite rules available to entrants before they confirm a reservation | • Campsite<br>• CampsiteRulesRepository<br>• Reservation |

---

## 2. Communication Models

### Class: Notification
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store notification messages, sender ID, recipient ID, and related lottery ID (US 02.10.01)<br>• Record when notifications were created<br>• Keep track of whether a notification has been read<br>• Provide notification records for owner history and admin review (US 02.10.02, US 03.08.01) | • User<br>• Lottery<br>• NotificationRepository |

### Class: Message
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store messages between campsite owners and entrants with reservations (US 02.12.01, US 01.14.01)<br>• Record the sender, recipient, campsite, reservation, message text, and timestamp<br>• Keep message records available for administrative review (US 03.12.01) | • User<br>• Reservation<br>• MessageRepository<br>• EntrantMessageRepository |

---

## 3. Repositories and Services

### Class: AccountRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Handle account registration and login using Firebase Authentication (US 01.09.01)<br>• Allow users to sign in using a username and password<br>• Manage authentication sessions and logout<br>• Verify passwords before sensitive actions such as account deletion (US 01.08.01)<br>• Handle login errors and return readable error messages | • User<br>• UserRepository<br>• AccountRules<br>• DeviceAccountStore |

### Class: DeviceAccountStore
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store account information for optional trusted-device login (US 01.09.01)<br>• Keep saved passwords encrypted using Android Keystore<br>• Retrieve saved login credentials when a user chooses device login<br>• Remove saved credentials when device login is disabled | • User<br>• AccountRepository |

### Class: UserRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Save and load user profiles from Firestore (US 01.07.03)<br>• Update contact details, roles, notification settings, and trusted-device information (US 01.10.01, US 03.11.01)<br>• Handle profile deletion and cleanup of related user data (US 01.08.01)<br>• Retrieve user information for administrative browsing (US 03.02.01, US 03.05.01)<br>• Load a user's notifications, reservations, lotteries, and owned campsites<br>• Save user accessibility preferences and retrieve display names for user IDs (US 01.15.01) | • User<br>• AccountRepository<br>• Notification<br>• Reservation<br>• Lottery<br>• Campsite<br>• AccessibilitySettings<br>• UserNames |

### Class: CampsiteRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Register new campsites in Firestore and assign them to their owners (US 02.01.01, US 02.03.01)<br>• Validate campsite information before saving it<br>• Generate and store a unique QR code for each new campsite (US 02.02.01)<br>• Retrieve campsites belonging to an owner<br>• Update existing campsite information (US 02.01.03) | • Campsite<br>• User<br>• QRCodeService |

### Class: LotteryRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Create lotteries after validating their information and checking campsite ownership (US 02.04.01–US 02.04.05)<br>• Retrieve lotteries associated with an owner or campsite<br>• Update existing lotteries before winners have been drawn (US 02.04.06)<br>• Save lottery settings such as winner count and waitlist capacity (US 02.04.07)<br>• Allow eligible owners to add their campsites to shared lotteries<br>• Draw winners after registration closes using Firestore transactions (US 02.05.01) | • Lottery<br>• Campsite<br>• User |

### Class: EntrantLotteryRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve lotteries an entrant is waiting for, has won, or has lost (US 01.03.01, US 01.03.02)<br>• Keep entrant lottery information updated using Firestore listeners<br>• Allow entrants to leave a lottery waitlist (US 01.02.02)<br>• Allow winning entrants to decline their spots (US 01.04.03)<br>• Check lottery conditions before updating an entrant's status | • Lottery<br>• User<br>• EntrantLotteryRules |

### Class: ReservationRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve reservations belonging to a campsite owner (US 02.07.01, US 02.07.02)<br>• Retrieve reservations for a campsite to display booked dates (US 02.06.01)<br>• Allow owners to reject eligible reservations (US 02.08.01)<br>• Save reservation information in Firestore<br>• Keep reservation lists updated when their status changes | • Reservation<br>• Campsite<br>• User<br>• ReservationQueries |

### Class: EntrantReservationRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve an entrant's reservations (US 01.06.01, US 01.06.02)<br>• Confirm reservations for lottery winners after checking booking conditions (US 01.04.01, US 01.04.02)<br>• Check existing bookings to avoid selecting unavailable dates<br>• Allow entrants to cancel eligible reservations (US 01.07.01)<br>• Save reservations with the correct campsite and owner information | • Reservation<br>• Lottery<br>• Campsite<br>• EntrantReservationRules |

### Class: ReviewRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Save and retrieve campsite ratings submitted by entrants (US 01.13.01)<br>• Save and retrieve written campsite reviews (US 01.13.02)<br>• Allow entrants to update ratings or comments they previously submitted<br>• Update campsite rating and review lists when feedback changes<br>• Use Firestore transactions to keep individual feedback and campsite summaries consistent | • Review<br>• Campsite<br>• User |

### Class: CampsiteRulesRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Save rules and policies created by campsite owners (US 02.11.01)<br>• Check that the user updating the rules owns the campsite<br>• Retrieve existing campsite rules from Firestore<br>• Validate rules before saving changes | • CampsiteRules<br>• Campsite<br>• User<br>• RulesPolicy |

### Class: QRCodeService
| Responsibilities | Collaborators |
| :--- | :--- |
| • Generate unique promotional QR codes using campsite IDs (US 02.02.01)<br>• Convert QR code information into images that owners can display<br>• Parse and validate scanned campsite QR-code payloads (US 01.12.01)<br>• Resolve scanned codes to a campsite and report invalid or removed campsites | • Campsite<br>• CampsiteRepository<br>• ScanResult<br>• ScanQrScreen |

### Class: EntrantMessageRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Send messages from entrants to campsite owners about their reservations (US 01.14.01)<br>• Save messages in the shared Firestore messages collection<br>• Listen for messages addressed to a campsite owner and return them in newest-first order | • Message<br>• Reservation<br>• EntrantMessageRules<br>• MessageRules<br>• OwnerMessagesScreen |

### Class: EntrantMessageRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Verify that a saved reservation belongs to the entrant sending a message (US 01.14.01)<br>• Reject blank messages and invalid reservation-message requests<br>• Build messages containing the correct sender, owner, reservation, campsite, and timestamp | • Reservation<br>• Message<br>• MessageRules<br>• EntrantMessageRepository |

### Class: UserNames
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display user names instead of raw user IDs<br>• Identify user names that have not yet been loaded<br>• Supply fallback labels for missing or loading user profiles | • UserRepository<br>• rememberUserNames |

### Class: ReviewRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Filter out fully removed ratings and reviews (US 03.09.01, US 03.10.01)<br>• Order visible reviews with the entrant's own review first<br>• Convert numerical ratings into stars and summarize campsite ratings<br>• Check whether ratings and reviews can be submitted (US 01.13.01, US 01.13.02) | • Review<br>• Campsite<br>• ReviewsSection |

### Class: CampsitePhotos
| Responsibilities | Collaborators |
| :--- | :--- |
| • Identify campsite photo links that begin with HTTPS (US 02.01.02)<br>• Select the first HTTPS photo link stored on a campsite<br>• Return no photo link when none qualifies so CampsitePhoto can display a fallback scene | • Campsite<br>• CampsitePhoto |

### Class: AccessibilitySettings
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store user text-size, high-contrast, and reduced-motion preferences (US 01.15.01)<br>• Define available text sizes and their scaling factors<br>• Provide default accessibility preferences | • User<br>• AccessibilityScreen<br>• SpinachTheme<br>• AppMotionScale |

### Class: AppMotionScale
| Responsibilities | Collaborators |
| :--- | :--- |
| • Provide the animation-duration scale used by Compose (US 01.15.01)<br>• Disable animations when reduced motion is selected<br>• Read and respect the device's system animation-duration setting | • AccessibilitySettings<br>• MainActivity |

### Class: ExportService
| Responsibilities | Collaborators |
| :--- | :--- |
| • Convert reservation information into downloadable CSV files (US 01.05.02)<br>• Include campsite details, booking dates, and reservation status<br>• Support exporting reservation records, including cancelled reservations (US 01.07.02)<br>• Write CSV files to a location selected by the user | • Reservation<br>• Campsite |

### Class: NotificationRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Send notifications from campsite owners to entrants on their lottery waitlists (US 02.10.01)<br>• Check notification preferences before sending messages (US 01.10.01)<br>• Save notifications to Firestore with their sender, recipient, and related lottery<br>• Retrieve notification history for campsite owners (US 02.10.02)<br>• Retrieve notification logs for admin review (US 03.08.01) | • Notification<br>• User<br>• Lottery<br>• NotificationRules |

### Class: MessageRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Allow campsite owners to send messages to entrants with reservations (US 02.12.01)<br>• Check that the sender is allowed to message the entrant<br>• Store messages with their reservation and campsite information<br>• Retrieve message records for administrative review (US 03.12.01) | • Message<br>• User<br>• Reservation<br>• MessageRules |

---

## 4. Administration and Governance

### Class: AdminRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Check whether a user has administrator access (US 03.11.01)<br>• Retrieve campsite and user profile information for administrative browsing (US 03.04.01, US 03.05.01)<br>• Remove campsites, user profiles, and inappropriate campsite images (US 03.01.01–US 03.03.01)<br>• Remove owners and their associated campsites and lotteries when necessary (US 03.07.01)<br>• Retrieve ratings and reviews submitted for individual campsites<br>• Remove inappropriate ratings without deleting written reviews (US 03.09.01)<br>• Remove inappropriate written reviews without deleting numerical ratings (US 03.10.01)<br>• Keep campsite rating and review summaries synchronized through Firestore transactions | • User<br>• Campsite<br>• Lottery<br>• Review |

---

## 5. User Interface and Wow Factor Components

### Component: AccessibilityScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display text-size, high-contrast, and reduced-motion controls (US 01.15.01)<br>• Apply preference changes immediately and save them to the user's Firestore profile<br>• Restore previously saved preferences when a save fails<br>• Provide accessible controls and reset-to-defaults functionality | • User<br>• AccessibilitySettings<br>• UserRepository<br>• SpinachTheme |

### Component: ScanQrScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| • Launch the QR scanner for entrant campsite discovery (US 01.12.01)<br>• Resolve scanned promotional codes to existing campsites<br>• Open the matching campsite details screen<br>• Display errors for invalid QR codes, removed campsites, or failed lookups | • QRCodeService<br>• ScanResult<br>• CampsiteRepository<br>• CampsiteDetailsScreen |

### Component: CampsitePhoto
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display campsite photos from valid links when available<br>• Show a drawn scene while photos load or when photos are unavailable<br>• Provide image descriptions for accessibility when applicable | • Campsite<br>• CampsitePhotos<br>• LinkedPhoto<br>• CampScene |

### Component: ReviewsSection
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display campsite ratings, reviews, and rating summaries (US 01.13.01, US 01.13.02)<br>• Let entrants select star ratings and submit or edit comments<br>• Load current reviews and the entrant's previous feedback<br>• Refresh the campsite average after feedback changes | • Review<br>• ReviewRepository<br>• ReviewRules<br>• AdminRepository<br>• CampsiteRepository |

### Component: OwnerMessagesScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display incoming entrant messages for a campsite owner (US 01.14.01)<br>• Listen for updates and present messages in newest-first order<br>• Show campsite information, message text, and timestamps<br>• Display empty and error states | • EntrantMessageRepository<br>• Message |

### Component: SpinachTheme
| Responsibilities | Collaborators |
| :--- | :--- |
| • Apply light or dark colour schemes and shared component styles<br>• Apply high-contrast colours when requested (US 01.15.01)<br>• Scale typography according to user preferences<br>• Disable overscroll effects when reduced motion is enabled | • AccessibilitySettings<br>• MainActivity |

### Module: Shared UI Components (Components.kt)
| Responsibilities | Collaborators |
| :--- | :--- |
| • Provide reusable cards, menu tiles, navigation controls, labels, and empty-state elements<br>• Keep the app's design consistent across entrant, owner, and admin screens<br>• Use shared theme styling so accessibility preferences apply across screens | • SpinachTheme<br>• MainActivity<br>• EntrantApp<br>• OwnerApp<br>• AdminApp |

### Class: AccountRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate usernames, passwords, and account registration details (US 01.09.01)<br>• Normalize usernames and generate authentication email addresses<br>• Validate user contact information, including names and email addresses<br>• Check whether a saved login session can be resumed using a trusted device | • User<br>• AccountRepository<br>• DeviceAccountStore |

### Class: AdminRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Filter campsite and user information using case-insensitive searches (US 03.04.01, US 03.05.01)<br>• Identify uploaded campsite images for administrative review (US 03.06.01)<br>• Exclude empty image addresses when gathering campsite images<br>• Provide search and filtering logic for administrative screens | • Campsite<br>• AdminRepository<br>• AdminApp<br>• ImageRef<br>• ProfileSummary |

### Class: MessageRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate message content and reject empty messages (US 02.12.01)<br>• Check whether campsite owners are authorized to message entrants with reservations<br>• Verify that a reservation belongs to the owner sending a message<br>• Sort messages by creation time, displaying the newest messages first (US 03.12.01) | • Message<br>• Reservation<br>• MessageRepository<br>• EntrantMessageRules |

### Class: NotificationRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate notification content before sending (US 02.10.01)<br>• Identify entrants currently waiting in lotteries that have not been drawn<br>• Exclude entrants who have disabled notifications (US 01.10.01)<br>• Sort notification records from newest to oldest for owner history and administrative review (US 02.10.02, US 03.08.01) | • Notification<br>• NotificationRepository<br>• Lottery<br>• User |

### Class: ReservationQueries
| Responsibilities | Collaborators |
| :--- | :--- |
| • Identify active, past, cancelled, and rejected reservations (US 02.07.01, US 02.07.02, US 02.07.03, US 02.08.01)<br>• Retrieve unavailable booking dates for individual campsites (US 02.06.01)<br>• Determine whether a reservation has ended and whether an owner can reject it<br>• Calculate dates using UTC midnight timestamps<br>• Format reservation dates and date ranges for display | • Reservation<br>• ReservationRepository<br>• EntrantReservationRepository<br>• ReservationStatus |

### Class: EntrantReservationRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate whether entrants can cancel their reservations (US 01.07.01)<br>• Prevent cancellation of reservations belonging to other entrants, already cancelled reservations, or past reservations<br>• Validate reservation confirmation requirements, including winning the lottery, accepting campsite rules, and selecting available booking dates (US 01.04.01, US 02.11.01)<br>• Generate reservation confirmation messages containing campsite information and booking dates (US 01.05.01) | • Reservation<br>• Lottery<br>• ReservationQueries<br>• EntrantReservationRepository |

### Module: SearchLogic
| Responsibilities | Collaborators |
| :--- | :--- |
| • Search campsites by name or location using case-insensitive matching (US 01.01.01)<br>• Filter campsites by location, available dates, and maximum occupancy (US 01.01.02)<br>• Generate campsite summaries, rating labels, and detailed information (US 01.01.04, US 01.01.05)<br>• Find active lotteries associated with campsites<br>• Check whether entrants can join or leave lottery waitlists and provide appropriate button labels (US 01.01.06, US 01.02.01, US 01.02.02) | • Campsite<br>• Reservation<br>• Lottery<br>• ReservationQueries<br>• SearchScreen<br>• CampsiteDetailsScreen |

### Interface: ScanResult
| Responsibilities | Collaborators |
| :--- | :--- |
| • Represent the result of scanning a campsite QR code (US 01.12.01)<br>• Identify whether the scanned code belongs to an existing campsite<br>• Distinguish between successfully found campsites, invalid QR codes, and removed campsites<br>• Provide appropriate error messages when a campsite cannot be opened | • QRCodeService<br>• Campsite<br>• ScanQrScreen |

### Component: CampsiteDetailsScreen
| Responsibilities | Collaborators |
| :--- | :--- |
| • Display complete campsite information including location, description, capacity, tags, and ratings (US 01.01.05)<br>• Display campsite photos with fallback illustrations when images are unavailable<br>• Display the campsite's active lottery and its registration and booking details<br>• Allow entrants to join or leave the campsite's lottery waitlist (US 01.01.06, US 01.02.01, US 01.02.02)<br>• Display campsite ratings and reviews and allow entrants to submit feedback (US 01.13.01, US 01.13.02)<br>• Update displayed campsite information when ratings or reviews change | • Campsite<br>• Lottery<br>• ReviewsSection<br>• CampsitePhoto<br>• LotteryActions<br>• SearchLogic |

### Class: MainActivity
| Responsibilities | Collaborators |
| :--- | :--- |
| • Initialize the application and display the login screen or authenticated user interface<br>• Coordinate navigation between Entrant, Owner, and Admin interfaces (US 03.11.01)<br>• Manage active user sessions and role switching<br>• Apply accessibility settings including text scaling, high contrast, and reduced motion (US 01.15.01)<br>• Apply the application's theme and coordinate navigation to profile and accessibility settings<br>• Trigger checks for due lottery draws when the application resumes (US 02.05.01) | • User<br>• AccountRepository<br>• UserRepository<br>• EntrantApp<br>• OwnerApp<br>• AdminApp<br>• SpinachTheme<br>• AccessibilitySettings<br>• AppMotionScale<br>• LotteryRepository |

### Class: ProfileImage
| Responsibilities | Collaborators |
| :--- | :--- |
| • Convert user-selected profile pictures into Base64 JPEG data (US 01.07.03)<br>• Resize and compress images before storing them in the user profile<br>• Decode stored profile images for display in the application<br>• Handle invalid or unreadable image data | • User<br>• UserProfileOptions<br>• UserRepository |

### Class: CancellationConfirmation
| Responsibilities | Collaborators |
| :--- | :--- |
| • Generate confirmation messages when entrants cancel reservations (US 01.07.02)<br>• Provide the title and suggested filename for cancellation confirmations<br>• Create a cancelled copy of a reservation without modifying the original<br>• Prepare cancelled reservation information for CSV export | • Reservation<br>• ReservationQueries<br>• ReservationStatus<br>• ExportService |

### Class: EntrantNotificationRepository
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve notifications addressed to an entrant from Firestore<br>• Listen for real-time changes to received notifications<br>• Mark selected notifications as read using Firestore batch updates<br>• Report errors when notification retrieval fails | • Notification<br>• EntrantNotificationsScreen<br>• EntrantNotifications |

### Class: EntrantNotifications
| Responsibilities | Collaborators |
| :--- | :--- |
| • Identify notifications that have not been read by the entrant<br>• Extract the IDs of unread notifications<br>• Provide unread notification information to the entrant notification screen | • Notification<br>• EntrantNotificationRepository<br>• EntrantNotificationsScreen |

### Class: EntrantLotteryRules
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate whether an entrant can leave a lottery waitlist (US 01.02.02)<br>• Validate whether a lottery winner can decline their spot (US 01.04.03)<br>• Determine whether an entrant is waiting, won, lost, or declined<br>• Generate appropriate lottery result titles and messages (US 01.03.01, US 01.03.02) | • Lottery<br>• LotteryResult<br>• EntrantLotteryRepository<br>• EntrantLotteriesScreen |

### Class: RulesPolicy
| Responsibilities | Collaborators |
| :--- | :--- |
| • Validate campsite rules before they are saved (US 02.11.01)<br>• Enforce the maximum length of campsite rules<br>• Determine whether an entrant must acknowledge campsite rules before confirming a reservation<br>• Provide validation messages for invalid rules | • CampsiteRules<br>• CampsiteRulesRepository<br>• Reservation |

### Component: EntrantApp
| Responsibilities | Collaborators |
| :--- | :--- |
| • Coordinate navigation between campsite search, lotteries, reservations, notifications, and additional entrant features<br>• Display bottom navigation tabs for entrant functionality<br>• Open campsite reservation confirmation after a lottery win<br>• Provide navigation to QR scanning and application policies<br>• Manage back navigation between entrant screens | • SearchScreen<br>• EntrantLotteriesScreen<br>• EntrantReservationsScreen<br>• EntrantNotificationsScreen<br>• ConfirmReservationScreen<br>• ScanQrScreen |

### Component: OwnerApp
| Responsibilities | Collaborators |
| :--- | :--- |
| • Coordinate navigation between owner campsites, lotteries, reservations, and additional owner features<br>• Allow owners to access campsite registration and editing screens<br>• Open lottery creation, editing, and shared lottery functionality<br>• Provide access to waitlists, booked dates, notifications, messages, and campsite rules<br>• Display campsite QR codes for promotional use<br>• Manage bottom navigation tabs and back navigation | • Campsite<br>• QRCodeService<br>• CreateLotteryScreen<br>• OwnerLotteriesScreen<br>• OwnerReservationsScreen<br>• SharedLotteriesScreen<br>• CampsiteFormScreen |

### Component: AdminApp
| Responsibilities | Collaborators |
| :--- | :--- |
| • Coordinate administrative navigation between campsite, profile, image, and content moderation screens<br>• Display campsite and user information for administrative review<br>• Allow admins to remove campsites, profiles, owners, and inappropriate images<br>• Provide confirmation dialogs before destructive actions<br>• Allow admins to remove inappropriate ratings and written reviews independently (US 03.09.01, US 03.10.01)<br>• Display notification and message logs for administrative review | • AdminRepository<br>• AdminRules<br>• Review<br>• NotificationRepository<br>• MessageRepository<br>• UserNames |

### Module: SearchEngine
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve available campsites from Firestore (US 01.01.01)<br>• Search campsites by name or location using the search logic functions<br>• Retrieve active reservations when availability filtering is requested<br>• Filter campsites by location, booking dates, and guest capacity (US 01.01.02)<br>• Report when no campsites match a search | • Campsite<br>• Reservation<br>• SearchLogic<br>• SearchScreen |

### Module: LotteryActions
| Responsibilities | Collaborators |
| :--- | :--- |
| • Retrieve the signed-in entrant's identifier for lottery operations<br>• Find an active lottery associated with a campsite<br>• Allow entrants to join lottery waitlists using Firestore transactions (US 01.02.01)<br>• Allow entrants to leave lottery waitlists before the draw (US 01.02.02)<br>• Validate joining and leaving conditions through search and lottery rules | • Lottery<br>• SearchLogic<br>• CampsiteDetailsScreen |
