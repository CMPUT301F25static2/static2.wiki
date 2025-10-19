## Event

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Store and manage event details such as name, date, time , and location                                                                                           |        EventController, Database            |
| Register new users for an event and record their registration date                                                                                           | WaitingList                   |
| Communicate user registration data to the database for storage and retrieval                                                                                           | EventController Database                   |

## WaitingListController

| Responsibilities | Collaborators |
|------------------|----------------|
| Coordinate logic for adding or removing users from waiting lists | WaitingList |
| Select users from the list when event spots become available | Database |
| Ensure database consistency after updates or list changes | User |
| Interface between waiting list data and user-facing components | — |



## Entrant

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Store personal and identification data for each user                                                                                           |        AuthSession, Database            |
| Manage Personal preferences                                                                                           | Notification, Event                   |
| Update profile information                                                                                           | ProfileView, Database                  |


## AuthSession

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Handle user authentication and maintain secure session information                                                                                           |        Database            |
| Validate login credentials and verify entrant identity                                                                                           | Database                   |
| Manage sign-in, sign-out, and session expiration processes                                                                                          | Database                  |


## WaitingListController

| Responsibilities | Collaborators |
|------------------|----------------|
| Coordinate logic for adding or removing users from waiting lists | WaitingList, Database |
| Select users from the list when event spots become available | WaitingList, Database |
| Ensure database consistency after updates or list changes | User, Database |
| Interface between waiting list data and user-facing components | WaitingList, User |

---

## EventController

| Responsibilities | Collaborators |
|------------------|----------------|
| Create, modify, and delete event records | Event, Organizer, Database |
| Manage organizer requests to edit or update event details | Organizer, Event |
| Handle data validation for event creation | Event |
| Communicate updates between database and event-related views | Database, EventListView |

---

## EventListView

| Responsibilities | Collaborators |
|------------------|----------------|
| Display all active and upcoming events to users | Database |
| Allow users to search, sort, and filter events | Database |
| Retrieve and format event data for display | EventController, Database |
| Handle user interactions for event viewing | User |

---

## ProfileView

| Responsibilities | Collaborators |
|------------------|----------------|
| Display entrant profile details (name, email, participation history) | ProfileController, Entrant |
| Provide interface for reviewing and verifying stored information | ProfileController, Entrant |
| Show updated information from the controller | ProfileController, Database |
| Support profile editing or deletion requests | ProfileController |

---

## ProfileController

| Responsibilities | Collaborators |
|------------------|----------------|
| Update entrant profile information upon request | Database, ProfileView, Entrant |
| Manage profile deletion or deactivation | Database, ProfileView |
| Synchronize profile data between view and database | Database, Entrant |
| Validate profile input and handle exceptions | Database |

---

## Notification

| Responsibilities | Collaborators |
|------------------|----------------|
| Inform entrants about waiting list or lottery status | WaitingListController, WaitingList |
| Provide updates related to event registration or cancellations | Event, WaitingList |
| Deliver timely notifications to users | NotificationManager |
| Manage message formatting and delivery | Database, NotificationManager |

---

## NotificationManager

| Responsibilities | Collaborators |
|------------------|----------------|
| Generate and send notifications to entrants | Entrant, Notification |
| Update notification status (read/unread) | Notification, Database |
| Retrieve and track notifications for display or auditing | NotificationView, Database |
| Manage lottery results and inform users | Entrant, Notification |

---

## NotificationView

| Responsibilities | Collaborators |
|------------------|----------------|
| Display notification messages and lottery results | NotificationManager, Entrant |
| Provide user-friendly layout for notifications | NotificationManager |
| Allow users to view current and past notifications | NotificationManager |
| Refresh display upon updates | NotificationManager |

---

## QRCodeScanner

| Responsibilities | Collaborators |
|------------------|----------------|
| Scan QR codes for event identification or check-in | EventView, Database |
| Retrieve event or entrant data from scanned code | Database, Entrant |
| Capture device information for verification | Device, Database |
| Communicate scan results to event controller | EventController, EventView |

---

## QRCodeGenerator

| Responsibilities | Collaborators |
|------------------|----------------|
| Generate unique QR codes for events | Event, Organizer |
| Encode event-specific data securely | Event |
| Provide QR codes for event access and check-in | EventController, Organizer |
| Manage code generation and distribution | EventController |

---

## Organizers

| Responsibilities | Collaborators |
|------------------|----------------|
| Create and manage events (details, capacity, schedule) | EventController, Database |
| Oversee waiting lists to ensure fair and efficient admission | WaitingList, WaitingListController |
| Send notifications or updates to participants | NotificationManager, Entrant |
| Coordinate with event and notification managers to ensure smooth operations | EventManager, NotificationManager |

---

## DatabaseManager

| Responsibilities | Collaborators |
|------------------|----------------|
| Handle all database read, write, and update operations | Firebase |
| Manage data consistency and synchronization across system modules | EventController, ProfileController |
| Provide secure access for other controllers | AuthSession, Admin |
| Handle errors and data recovery for database operations | Firebase, Admin |

---

## Admin

| Responsibilities | Collaborators |
|------------------|----------------|
| Manage and monitor system-wide operations | Database, ProfileController |
| Delete outdated or inappropriate profiles and events | ProfileView, EventController |
| Oversee database integrity and enforce system policies | DatabaseManager, Database |
| Support controllers in maintaining data consistency | ProfileController, EventController |




