

## WaitingList

| Responsibilities | Collaborators |
|------------------|----------------|
| Holds list of interested entrants for an event | Event, Entrant |
| Tracks cancelled entrants | Database |
| Sends logs to database | Database |
| Notify entrants on status | Entrant, Database |



## Entrant

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Store personal and identification data for each entrants                                                                                           |        AuthSession, Database            |
| Manage Personal preferences                                                                                           | Notification, Event                   |
| Update profile information                                                                                           | ProfileViewModel, Database                  |
| Store notification preference |
| Validate and update profile information |


## AuthSession

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Handle entrant authentication and maintain secure session information                                                                                           |        Database            |
| Validate login credentials and verify entrant identity                                                                                           | Database                   |
| Manage sign-in, sign-out, and session expiration processes                                                                                          | Database                  |


## WaitingListController

| Responsibilities | Collaborators |
|------------------|----------------|
| Coordinate logic for adding or removing Entrants from waiting lists | WaitingList, Database |
| Select Entrants from the list when event spots become available | WaitingList, Database |
| Ensure database consistency after updates or list changes | Entrant, Database |
| Interface between waiting list data and Entrant-facing components | WaitingList, Entrant |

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
| Display all active and upcoming events to Entrants | Database |
| Allow Entrants to search, sort, and filter events | Database |
| Retrieve and format event data for display | EventController, Database |
| Handle Entrant interactions for event viewing | Entrant |

---

## ProfileFragment

| Responsibilities | Collaborators |
|------------------|----------------|
| Display entrant profile details (name, email, participation history) | ProfileController, Entrant |
| Provide interface for reviewing and verifying stored information | ProfileController, Entrant |
| Show updated information from the controller | ProfileController, Database |
| Support profile editing or deletion requests | ProfileController |

---

## ProfileViewModel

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
| Deliver timely notifications to Entrants | NotificationManager |
| Manage message formatting and delivery | Database, NotificationManager |

---

## NotificationManager

| Responsibilities | Collaborators |
|------------------|----------------|
| Generate and send notifications to entrants | Entrant, Notification |
| Update notification status (read/unread) | Notification, Database |
| Retrieve and track notifications for display or auditing | NotificationView, Database |
| Manage lottery results and inform Entrants | Entrant, Notification |

---

## NotificationView

| Responsibilities | Collaborators |
|------------------|----------------|
| Display notification messages and lottery results | NotificationManager, Entrant |
| Provide Entrant-friendly layout for notifications | NotificationManager |
| Allow Entrants to view current and past notifications | NotificationManager |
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

## Device

| Responsibilities | Collaborators |
|-----------------|---------------|
| Identify and provide the device ID | AuthSession, Entrant |
| Store and retrieve device information securely | Database |
| Verify device identity for user authentication | AuthSession, Entrant |
| Communicate device details to other system modules as needed | Database, AuthSession |

## REPOSITORIES

### EventRepository

| Responsibilities | Collaborators |
|-----------------|---------------|
| Create, modify, delete event records | |
| Manage organizer requests to edit/ update event details |
| Handle data validation for event creation |
| Communicate updates between database and event views |
| Provide LiveData for avaialble events |
| Find events by ID, organizer, or list of IDS |
| Update events status based on date |
| Manage event poster uploads to Firebase Storage |
| Generate and upload QR codes for events |
| Filter events with open registration |

### RegistrationRepository

| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles logic for adding/removing entrants from waiting list |
| Select entrants from list when event spots open up | 
| Ensure database remains updated after changes |
| Interface for waiting list data and entrant components |
| Register user for events | 
| Unregister user for events | 
| Find registrations by entrant or event ID | 
| Get registrations filtered by status | 
| Watch registration count | 
| Handles logic for accepting inviation |


### NotificationRepository
| Responsibilities | Collaborators |
|-----------------|---------------|


### EntrantRepository

| Responsibilities | Collaborators |
|-----------------|---------------|

### EventListLiveData

| Responsibilities | Collaborators |
|-----------------|---------------|

### EventListData

| Responsibilities | Collaborators |
|-----------------|---------------|



## MAIN ACTIVITIES


### EntrantMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|


### OrganizerMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|

### AdminMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|


## MODEL


### Admin
| Responsibilities | Collaborators |
|-----------------|---------------|

### Entrant
| Responsibilities | Collaborators |
|-----------------|---------------|

### Event

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Store and manage event details such as name, date, time , and location                                                                                           |        EventController, Database            |
| Register new entrants for an event and record their registration date                                                                                           | WaitingList                   |
| Communicate entrants registration data to the database for storage and retrieval                                                                                           | EventController Database                   |
| Track attendee counts | Organizer |
| Store poster and QR code URLs | EventAdapter |
| Manage Event Status | EvenStatus, EventController |


### ImageItem
| Responsibilities | Collaborators |
|-----------------|---------------|
| Represents an image in a system | Admin |
| Used by admin to view and manage all uploaded images | Admin |


### NotificationLog
| Responsibilities | Collaborators |
|-----------------|---------------|
| Displays Notification Log to admins | Admin, NotificationModel |


### Organizer
| Responsibilities | Collaborators |
|-----------------|---------------|
| Add events to organizer's created event's list | Event |
| Remove events from organizer's created event's list  | Event |
| Add events to joined events list | Event |
| Remove events from joined events list | Event |
| Check if organizer is the creator of a specific event | Event |
| Create a new event | Event | 
| Get counts of both created and joined events | Event

### Registration 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Holds info of a registration for an event by an entrant | EntrantRegistrationStatus |

### User 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Get user type | Organizer, ProfileSetupActivity |
| Get userId, name, email, phone | Organizer, ProfileSetupActivity |


# Notification

### MyFirebaseMessagingService 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles incoming Firebase Cloud Messaging and token updates | FireBaseMessagingService |
| Extracts message data and shows notification | NotificationController |
| Updates the user's token in Firebase | ProfileSetupActivity |

### NotificationController
| Responsibilities | Collaborators |
|-----------------|---------------|
| Controls app notifications , including sending notifications and displaying | MyFirebaseMessagingService, EventDetailsFragment, EntrantsFragment, OrganizerEventDrawFragment |
| Displays notifications for entrants | EntrantMainActivity, NotificationsFragment |


### NotificationModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles saving, updating and linking notifications to events and recipients | NotificationLog, NotificationsListAdapter, NotificationsFragment, AdminLogFragment |

# ADMIN

### AdminEventFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Serve as an events screen for the admin | Event, EventAdapter, Firebase |

### AdminHomeFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Home screen for admin | AdminMainActivity |
| Handle item clicking logic | Events, Users, Images, Logs

### AdminHomeViewModel 
| Responsibilities | Collaborators |
|-----------------|---------------|

### AdminImagesAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Allows for the viewing and the deleting of images | AdminImagesFragment |


### AdminImagesFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment for admins to view and delete images | AdminHomeFragment

### AdminImageViewModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| View model for admin image screens | AdminImagesFragment
| Manages fetching and deleting images from Firebase | Firebase | 

### AdminLogFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment for admins to view all notification logs | AdminHomeFragment |
|

### AdminLogViewModel 
| Responsibilities | Collaborators |
|-----------------|---------------|
| ViewModel for admin notification logs screen | AdminLogFragment |

### NotificationLogsAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Adapter for displaying logs | AdminLogFragment |

### AdminUsersFragment 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Serves as user screen for the admin | AdminHomeFragment |
| Sets up list of users | Firebase |

### AdminUserViewModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| Search screen for admins | 

### UserAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Adapter for user screens for admin | AdminEventFragment, AdminUsersFragment |

## ENTRANT


### EventAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Adapter class for displaying a list of events | AdminEventFragment, HomeFragment|
| Construct an EventAdapter with a specified event list | AdminEventFragment, HomeFragment |
| Update with new events and notifies observers of any changes | HomeFragment |
| Creates a new ViewHolder based on event item layout | RecyclerView |
| Sets the event details, including title, waitlist count, status, dates and times | ViewHolder, RegistrationRepository, Event |
| Return the text of the number of entrants | Event |
| Return formatted date range for the event | Event |
| Return formatted session start time | Event | 
| Provide interface for listening for event clicks | AdminEventFragment, HomeFragment |

### EventDetailsFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Subclass for entrants to view event details | EntrantRepository |


### HomeFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Displays home screen for entrants | EventAdapter |
| Sets up the RecyclerView with UI elements | EventAdapter, HomeViewModel |


### HomeViewModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| View model for the HomeFragment that manages event lists | EventRepository, RegistrationRepository|




# NOTIFICATIONS


### NotificationsFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles logic for displaying the information | AdminMainActivity, OrganizerMainActivity |

### NotificationsListAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Adapter for the Fragment | NotificationsFragment |


### NotificationsViewModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| ViewModel that manages and observes notification data for current user| User |
| Gets data on current user from database | Firebase |


### NotificationTemplate
| Responsibilities | Collaborators |
|-----------------|---------------|
| Provide template for notification titles and messages | EventDetailsFragment, OrganizerEventDrawFragment| 


# ORGANIZER

## adapter

### EntrantAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Listens for changes in status | EntrantsFragment, Organizer  |


### OrganizerEventAdapter
| Responsibilities | Collaborators |
|-----------------|---------------|
| Contains the interface for button clicks | RegistrationRepository, Event, OrganizerHomeFragment, Organizer  |

## fragment

### DialogCustomContent
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment to edit title, description, location | OrganizerEventInfoFragment, Organizer  |

### DialogUpdateStatus
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment to update event status | OrganizerEventInfoFragment, Organizer  |


### EntrantsFragment
| Responsibilities | Collaborators |
|-----------------|---------------| 
| Displays entrants by registration status | EntrantRepository, RegistrationRepository, Organizer |
| Handles logic for filering lists of confirmed, waiting, selected, and cancelled| EntrantRepository, RegistrationRepository, Organizer  |

### ImageViewerFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles logic for viewing an image poster | OrganizerEventShowcaseFragment, Organizer 

### OrganizerEventCreateFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment for creating new events | EventRepository, Organizer  |
| Handles the logic for creating an event with details etc. | EventRepository, Organizer  |

### OrganizerEventDrawFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment for lottery draws | EventRepository, RegistrationRepository, NotificationController, Organizer  | 
| Handles the logic of drawing a random entrant| EventRepository, RegistrationRepository, Organizer  |
| Handles proper inputting of information etc| EventRepositroy, RegistrationRepository, Organizer  |

### OrganizerEventInfoFragment 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Allow for displaying and editing of event details | EventRepository, Organizer  |
| Create new event with specific id | Self, Organizer  |
| Load event data from repository | EventRepository |
| Setup view based on event data | Self |

### OrganizerEventQrcodeFragment 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment for displaying event QR code and event details | EventRepository, Organizer  |
| Handle logic for getting and setting the QR code url | EventRepository, Organizer  | 

### ImageSelectionDialog
| Responsibilities | Collaborators |
|-----------------|---------------|
| Dialog fragment for selecting a new poster for the event | EventRepository, Organizer  |
| Handle logic of getting an image and setting the image as poster | EventRepository, Organizer  |

### OrganizerEventShowcaseFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Showcase event details and statistics to organizers | EventRepository, Organizer |


### OrganizerHomeFragment 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Fragment to display organizer events on home screen | OrganizerEventAdapter, EventRepository |
| Handles logic of creating and destroying different views | Self |


#PROFILE

### ProfileFragment
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles logic of updating profile information | ProfileViewModel, FragmentProfileBinding |
| Observe the different profile fields and update when save button clicked | ProfileViewModel |

### ProfileSetupActivity 
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handle logic for setup profile for first time user | Self |
| Saves information to database | Firebase | 
| Fetch FCM token and save to profile | Firebase |
| Navigate to proper homescreen based on user type | EntrantMainActivity, OrganizerMainActivity, AdminMainActivity |
| Ask permission to send notification and handle answer logic | Self |

### ProfileViewModel
| Responsibilities | Collaborators |
|-----------------|---------------|
| ViewModel for profile screen | Firebase |
| Load user profile from database | Firebase  |
| Save user profile changes into database | Firebase |

#UTILS

### CSVExportUtil
| Responsibilities | Collaborators |
|-----------------|---------------|



### UserManager
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handle anonymous log in, no need for password/username | FirebaseAuth |


## MainActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles navigation logic to proper User type screens | EntrantMainActivity, OrganizerMainActivity, AdminMainActivity |
| Saves user type so no re log in required | FirebaseAuth |





















