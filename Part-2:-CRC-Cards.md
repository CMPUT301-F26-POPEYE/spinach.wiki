# Part 2: CRC Cards

This document outlines the Class-Responsibility-Collaboration (CRC) cards for the Campsite Lottery application, mapped to the system's user stories.

---

## 1. Core Domain Models

### Class: User
| Responsibilities | Collaborators |
| :--- | :--- |
| • Identify user via device ID without username/password (US 01.09.01)<br>• Store contact info: name, email, phone number (US 01.07.03)<br>• Update or delete profile (US 01.07.03, US 01.08.01)<br>• Manage notification opt-in/opt-out status (US 01.10.01)<br>• Support acting across roles (Entrant, Owner, Admin) (US 03.11.01) | • Notification<br>• Reservation<br>• Message<br>• Lottery |

### Class: Campsite
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store campsite attributes: name, location, description, max occupancy, map coordinates, tags, images (US 01.01.04, US 02.01.02)<br>• Provide summary and detailed views (US 01.01.04, US 01.01.05, US 02.01.04)<br>• Update campsite details (US 02.01.03)<br>• Link to associated promotional QR code (US 01.12.01, US 02.02.01)<br>• Track ratings and user reviews (US 01.01.04, US 01.13.01)<br>• Track associated owner ID (US 02.03.01) | • User<br>• Review<br>• QRCodeService<br>• Lottery<br>• Reservation |

### Class: Lottery
| Responsibilities | Collaborators |
| :--- | :--- |
| • Link to one or multiple campsites (US 02.04.01, US 02.04.02)<br>• Manage lottery parameters: registration dates, booking period, winner count, waitlist capacity (US 02.04.03–US 02.04.07)<br>• Allow entrants to join or leave the waitlist (US 01.01.06, US 01.02.01, US 01.02.02)<br>• Maintain waitlist roster (US 02.09.01)<br>• Automatically draw random winners after registration closes (US 02.05.01)<br>• Track entrant lottery states (Waitlisted, Won, Lost, Declined) (US 01.03.01, US 01.03.02, US 01.04.03) | • Campsite<br>• User<br>• NotificationService<br>• Reservation |

### Class: Reservation
| Responsibilities | Collaborators |
| :--- | :--- |
| • Record reserved campsite and booking dates selected by winning entrant (US 01.04.01, US 01.04.02)<br>• Record acknowledgment of campsite rules/policies (US 02.11.01)<br>• Track status: Active, Past, Cancelled, Rejected (US 01.06.01, US 01.06.02, US 02.07.01–US 02.07.03)<br>• Allow entrant cancellation (US 01.07.01)<br>• Allow owner rejection (US 02.08.01) | • User<br>• Campsite<br>• ExportService<br>• NotificationService<br>• Message |

### Class: Review
| Responsibilities | Collaborators |
| :--- | :--- |
| • Hold numeric rating and feedback submitted by entrant (US 01.13.01)<br>• Link review to target campsite and author ID (US 01.01.04, US 01.13.01) | • Campsite<br>• User |

---

## 2. Communication Models

### Class: Notification
| Responsibilities | Collaborators |
| :--- | :--- |
| • Hold alert content, recipient ID, sender ID, timestamp, and type (US 01.03.01, US 01.03.02, US 02.10.01)<br>• Maintain read status and delivery logs for audits (US 02.10.02, US 03.08.01) | • User<br>• NotificationService |

### Class: Message
| Responsibilities | Collaborators |
| :--- | :--- |
| • Store text message, sender ID (owner), receiver ID (entrant), and timestamp (US 02.12.01)<br>• Associate communication with specific reservation ID (US 02.12.01)<br>• Maintain audit records for administrative review (US 03.12.01) | • User<br>• Reservation<br>• AdminController |

---

## 3. Services and Utilities

### Class: CampsiteSearchEngine
| Responsibilities | Collaborators |
| :--- | :--- |
| • Search and filter campsites by location, date, and guest capacity (US 01.01.01, US 01.01.02)<br>• Aggregate and return filtered lists of campsite summaries (US 01.01.03, US 01.01.04) | • Campsite<br>• Reservation |

### Class: QRCodeService
| Responsibilities | Collaborators |
| :--- | :--- |
| • Generate unique promotional QR codes linking to campsite details (US 02.02.01)<br>• Decode scanned QR payloads and direct entrant to the corresponding campsite (US 01.12.01) | • Campsite |

### Class: ExportService
| Responsibilities | Collaborators |
| :--- | :--- |
| • Format and export reservation confirmations as downloadable CSV files (US 01.05.02)<br>• Format and export cancellation records as downloadable CSV files (US 01.07.02) | • Reservation |

### Class: NotificationService
| Responsibilities | Collaborators |
| :--- | :--- |
| • Check user notification preferences before sending (US 01.10.01)<br>• Dispatch automated notifications for lottery wins/losses (US 01.03.01, US 01.03.02)<br>• Dispatch reservation confirmation and cancellation alerts (US 01.05.01, US 01.07.02)<br>• Dispatch broadcast notifications from campsite owners to waitlists (US 02.10.01)<br>• Log all sent notifications for owner review and admin audits (US 02.10.02, US 03.08.01) | • Notification<br>• User<br>• Lottery<br>• Reservation |

---

## 4. Administration & Governance

### Class: AdminController
| Responsibilities | Collaborators |
| :--- | :--- |
| • Browse and remove registered campsites (US 03.01.01, US 03.04.01)<br>• Browse and remove profiles or policy-violating owners (US 03.02.01, US 03.05.01, US 03.07.01)<br>• Browse and remove uploaded images (US 03.03.01, US 03.06.01)<br>• Review notification logs (US 03.08.01)<br>• Review owner-to-entrant message logs (US 03.12.01)<br>• Manage and serve platform policies and guidelines (US 01.11.01) | • Campsite<br>• User<br>• Notification<br>• Message |
