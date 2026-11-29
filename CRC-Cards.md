
CRC cards were updated with the help of ChatGPT, OpenAI, "CMPUT 301 Update Lottery Listing", November 29, 2026.

## 1. Core Domain Models

### Class: User
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store user information including username, name, email, phone number, and profile image (US 01.07.03)<br>• Allow users to update or delete their profile information (US 01.07.03, US 01.08.01)<br>• Keep track of notification preferences and trusted devices (US 01.09.01, US 01.10.01)<br>• Support switching between Entrant, Owner, and Admin roles (US 03.11.01) | • AccountRepository<br>• UserRepository<br>• DeviceAccountStore<br>• Notification |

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
| • Store messages sent by campsite owners to entrants with reservations (US 02.12.01)<br>• Record the sender, recipient, campsite, reservation, message text, and timestamp<br>• Keep message records available for administrative review (US 03.12.01) | • User<br>• Reservation<br>• MessageRepository |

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
| • Save and load user profiles from Firestore (US 01.07.03)<br>• Update contact details, roles, notification settings, and trusted-device information (US 01.10.01, US 03.11.01)<br>• Handle profile deletion and cleanup of related user data (US 01.08.01)<br>• Retrieve user information for administrative browsing (US 03.02.01, US 03.05.01)<br>• Load a user's notifications, reservations, lotteries, and owned campsites | • User<br>• AccountRepository<br>• Notification<br>• Reservation<br>• Lottery<br>• Campsite |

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
| • Generate unique promotional QR codes using campsite IDs (US 02.02.01)<br>• Convert QR code information into images that owners can display<br>• Interpret valid QR code information to identify the associated campsite (US 01.12.01) | • Campsite<br>• CampsiteRepository |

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
| • Check whether a user has administrator access (US 03.11.01)<br>• Retrieve campsite and user profile information for administrative browsing (US 03.04.01, US 03.05.01)<br>• Remove campsites, user profiles, and inappropriate campsite images (US 03.01.01–US 03.03.01)<br>• Remove owners and their associated campsites and lotteries when necessary (US 03.07.01)<br>• Retrieve ratings and reviews submitted for individual campsites<br>• Remove inappropriate ratings without deleting written reviews (US 03.09.01)<br>• Remove inappropriate written reviews without deleting numerical ratings (US 03.10.01) | • User<br>• Campsite<br>• Lottery<br>• Review |
