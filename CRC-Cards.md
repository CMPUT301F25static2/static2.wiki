Event

Responsibilities:

Store and manage event details such as name, date, time, and location.

Register new users for an event and record their registration date.

Enforce event restrictions such as capacity limits or eligibility rules.

Communicate user registration data to the database for storage and retrieval.

Collaborators:
Organizer, User, Database, Waiting List

Waiting List

Responsibilities:

Maintain a dynamic list of users waiting to join a full event.

Update the participant list automatically when a registered entrant cancels.

Track user positions in the queue and handle movement as spots open.

Send relevant updates and logs to the database for consistency.

Collaborators:
Users, Database

Entrant

Responsibilities:

Store personal and identification data for each user.

Manage personal preferences, such as notification settings or event interests.

Participate in events, lotteries, or waiting lists through system interfaces.

Interact with authentication, notifications, and event systems.

Collaborators:
Notification, Event, AuthSession

AuthSession

Responsibilities:

Handle user authentication and maintain secure session information.

Validate login credentials and verify entrant identity.

Manage sign-in, sign-out, and session expiration processes.

Collaborators:
Database

WaitingListController

Responsibilities:

Coordinate logic for adding or removing users from waiting lists.

Select users from the list when event spots become available.

Ensure database consistency after user updates or changes in list order.

Interface between the waiting list data and user-facing components.

Collaborators:
Waiting List, Database, User

EventController

Responsibilities:

Create, modify, and delete event records.

Manage organizer requests to edit or update event details.

Handle data validation and interaction with the event database.

Collaborators:
Organizer

EventListView

Responsibilities:

Display all active and upcoming events to users.

Allow users to search, sort, and filter events based on preferences.

Retrieve event data from the database and present it visually.

Collaborators:
Database

ProfileView

Responsibilities:

Display entrant profile details, such as name, email, and participation history.

Provide an interface for users to review or verify their stored information.

Collaborators:
ProfileController, Entrant

ProfileController

Responsibilities:

Update entrant profile information upon user request.

Manage profile deletion or deactivation.

Synchronize profile data between the view and the database.

Collaborators:
Database, ProfileView, Entrant

Notification

Responsibilities:

Inform entrants about their waiting list or lottery status.

Provide timely updates related to event registration or cancellations.

Serve as a communication link between backend processes and users.

Collaborators:
WaitingListController, Waiting List

NotificationManager

Responsibilities:

Generate, send, and manage notifications to entrants.

Update notification status (e.g., read/unread).

Retrieve and track all notifications for auditing or display.

Manage lottery results and inform users of outcomes.

Collaborators:
Entrant, Notification

NotificationView

Responsibilities:

Display notification messages and lottery results to the entrant.

Allow users to view current and past notifications in a user-friendly layout.

Collaborators:
NotificationManager

QRCodeScanner

Responsibilities:

Scan QR codes associated with events for identification or check-in.

Retrieve relevant event or entrant data based on the scanned code.

Capture device information to ensure secure and verifiable usage.

Collaborators:
EventView, Device, Entrant, Database

QRCodeGenerator

Responsibilities:

Generate unique QR codes for events to assist with registration or check-in.

Encode event-specific data securely in the generated QR codes.

Provide QR codes to organizers and users for event access.

Collaborators:
Event, Organizer

Organizers

Responsibilities:

Create and manage events, including details, capacity, and schedule.

Oversee the waiting list to ensure fair and efficient admission.

Send notifications or updates to participants.

Coordinate with event and notification managers to ensure smooth operation.

Collaborators:
Database, Entrants, EventManager, NotificationManager

DatabaseManager

Responsibilities:

Handle all database read, write, and update operations.

Manage data consistency and synchronization across system modules.

Interface with Firebase or similar backend systems for data storage.

Collaborators:
Firebase

Admin

Responsibilities:

Manage and monitor system-wide operations.

Delete inappropriate or outdated profiles and events.

Oversee database integrity and ensure compliance with system policies.

Support controllers in maintaining data consistency.

Collaborators:
Entrant, Database, ProfileView, ProfileController, EventController