## Firebase FireStore
| Responsibilities | Collaborators |
|------------------|----------------|
| Database for the app that manages data | EntrantRepository, EventRepository, RegistrationRepository, EventListLiveData, EventLivedata |

## AuthSession (FirebaseAuth)

| Responsibilities                                                                                           | Collaborators                   |
|------------------------------------------------------------------------------------------------------------|---------------------------------|
| Handle entrant authentication and maintain secure session information                                                                                           |        Firebase Firestore           |
| Validate login credentials and verify entrant identity                                                                                           | Firebase Firestore                   |
| Manage sign-in, sign-out, and session expiration processes                                                                                          | Firebase Firestore               |



## QRCodeScanner

| Responsibilities | Collaborators |
|------------------|----------------|
| Scan QR codes for event identification | EventRepository, Firebase Firestore  |
| Retrieve event or entrant data from scanned code | Firebase Firestore  EntrantRepository |
| Capture device information for verification | Device, Firebase Firestore |
| Communicate scan results to entrant| EntrantMainActivity|

---

## QRCodeGenerator
| Responsibilities | Collaborators |
|------------------|----------------|
| Generate unique QR codes for events | EventRepository, Organizer |
| Encode event-specific data securely | EventLiveData |
| Provide QR codes for event access and check-in | EventRepository, Organizer |
| Manage code generation and distribution | EventRepository |

---

## Organizers

| Responsibilities | Collaborators |
|------------------|----------------|
| Create and manage events (details, capacity, schedule) | EventRepository, Firebase Firestore |
| Oversee waiting lists to ensure fair and efficient admission | RegistrationRepository |
| Send notifications or updates to participants | NotificationFragment, EntrantRepository |


## Admin

| Responsibilities | Collaborators |
|------------------|----------------|
| Manage and monitor system-wide operations | Firebase Firestore,  ProfileViewModel |
| Delete outdated or inappropriate profiles and events | ProfileViewModel, EventRepository |
| Oversee database integrity and enforce system policies | UserManager, Firebase Firestore |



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
| Create, modify, delete event records | Organizer, Admin  |
| Manage organizer requests to edit/ update event details | Organizer, Admin |
| Handle data validation for event creation | Self |
| Communicate updates between database and event views | Firebase Firestore, EventLiveData |
| Find events by ID, organizer, or list of IDS | Admin |
| Update events status based on date | Organizer
| Manage event poster uploads to Firebase Storage | Organizer |
| Generate and upload QR codes for events | Organizer | 
| Filter events with open registration | Entrant |

### RegistrationRepository

| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles logic for adding/removing entrants from waiting list | Organizer |
| Select entrants from list when event spots open up | Organizer |
| Ensure database remains updated after changes | EventListLiveData, EventLiveData |
| Interface for waiting list data and entrant components | EntrantRepository, EventListLiveData |
| Register user for events | Entrant |
| Unregister user for events | Entrant |
| Find registrations by entrant or event ID | Organizer, Admin|
| Get registrations filtered by status | EventLiveData |
| Watch registration count | EventLiveData, Entrant|
| Handles logic for accepting invitation | Entrant | 


### EntrantRepository

| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles the logic of maintaining entrant data in the database | Firebase Firestore |
| Stores entrant information in the database | EntrantRepository, Firebase Firestore | 
| Updates entrant information | EntrantRepository, Firebase Firestore |


### EventListLiveData

| Responsibilities | Collaborators |
|-----------------|---------------|
| Live list of the events coming from database | Firebase Firestore |

### EventListData

| Responsibilities | Collaborators |
|-----------------|---------------|
| LiveData class of a single event coming from database | Firebase Firestore |



## MAIN ACTIVITIES


### EntrantMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles navigation to the event details page if app opened via QR code | QRCodeScanner|
| Handles logic for activity being re-initialized after shut down |



### OrganizerMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|
| Loads default fragment | Self |

### AdminMainActivity

| Responsibilities | Collaborators |
|-----------------|---------------|
| Loads default fragment | Self |
| Handles navigation between different screen logic | Self |


## MODEL


### Admin
| Responsibilities | Collaborators |
|-----------------|---------------|
| Extends user with supporting information | Self |

### Entrant
| Responsibilities | Collaborators |
|-----------------|---------------|
| Store personal and identification data for each entrants                                                                                           |        FirebaseAuth, Firebase Firestore           |
| Manage Personal preferences                                                                                           | Notification, Event                   |
| Update profile information                                                                                           | ProfileViewModel, Database                  |
| Store notification preference | Self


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
| Display entrant profile details (name, email, participation history) | Self, EntrantRepository |
| Provide interface for reviewing and verifying stored information | ProfileViewmodel, EntrantRepository |
| Show updated information from the controller | ProfileViewModel, Database |
| Support profile editing or deletion requests | ProfileViewModel |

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
| Delete user profiles from database | Firebase

#UTILS

### CSVExportUtil
| Responsibilities | Collaborators |
|-----------------|---------------|
|Export confirmed entrants of an event to CSV (name, email, phone, user ID)| RegistrationRepository, EntrantRepository|


### UserManager
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handle anonymous log in, no need for password/username | FirebaseAuth |


## MainActivity
| Responsibilities | Collaborators |
|-----------------|---------------|
| Handles navigation logic to proper User type screens | EntrantMainActivity, OrganizerMainActivity, AdminMainActivity |
| Saves user type so no re log in required | FirebaseAuth |





















