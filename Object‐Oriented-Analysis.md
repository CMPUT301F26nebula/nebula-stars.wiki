Below is the template for CRC cards, just copy and paste:

### Class: `ABC`
| Responsibilities | Collaborators |
| :--- | :--- |
| • detail1<br>• detail2<br>• detail3 | • `collab1`<br>• `collab2`<br>• `collab3` |


**To-Do (feel free to add more):**

* ~~Campsite~~

* ~~Reservation~~

* ~~WaitingList~~

* ~PoolingSystem~

* ~Notification~

* ~AvailabilitySchedule~

* ~~QRCodeHandler~~

* ~~FirebaseDB~~

* ~~Entrant~~

* ~~CampsiteOwner~~

* ~~Admin~~

* ~~UserProfile~~

* ~~ImageUpload~~

* ~~Geolocation~~

### Class: `Campsite`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds campsite data (title, price, capacity, cancellation policy, rules)<br>• Associate the campsite with its owner and geolocation <br>• Manage promotional imagery and QR access codes<br>• Manage booking availability and active waiting lists | • `Reservation`<br>• `WaitingList`<br>• `FirebaseDB`<br>• `AvailabilitySchedule`<br>• `QRCodeHandler`<br>• `CampsiteOwner`<br>• `ImageUpload`<br>• `Geolocation` |

### Class: `Reservation`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores reservation details (reservation ID, scheduled time/date)<br>• Link the booking to a specific campsite and entrant/user<br>• Tracks and updates invite status (invited, accepted/declined, cancelled, etc)<br>• Allows campsite owner to access the final list of reservations | • `Campsite`<br>• `PoolingSystem`<br>• `Notification`<br>• `AvailabilitySchedule`<br>• `FirebaseDB`<br>• `Entrant`<br>• `CampsiteOwner` |

### Class: `WaitingList`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Tracks entrants that are interested in reserving a campsite<br>• Tracks the registration timeframe (cannot join waitlist after a certain block of time)<br>• Provide entrants to the pooling system<br>• Provide total number of waiting entrants to campsite owner | • `Campsite`<br>• `PoolingSystem`<br>• `AvailabilitySchedule`<br>• `FirebaseDB`<br>• `Entrant`<br>• `CampsiteOwner`|

### Class: `PoolingSystem`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Receives all entrants from WaitingList and selects _N_ randomly based on capacity <br>• Sends reservation invites to the chosen entrants<br>• Ensures all available slots are full (i.e. if an entrant declines, pick another entrant)| • `Reservation`<br>• `WaitingList`<br>• `Notification`<br>• `FirebaseDB`<br>• `Entrant` |

### Class: `Notification`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds message content (title, body, timestamp, recipient)<br>• Sends alerts (push, in-app, or system notices) to the user's device/profile | • `PoolingSystem`<br>• `Reservation`<br>• `FirebaseDB`<br>• `Entrant` |

### Class: `AvailabilitySchedule`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Maintains a calendar view of availability for their campsite set by campsite owner<br>• Displays open dates and booking slots for entrants<br>• Allows chosen entrants to select which timeslot they would like to reserve on a first-come first-serve basis<br>• Updates slot status (open, booked/full)| • `Campsite`<br>• `Reservation`<br>• `PoolingSystem`<br>• `FirebaseDB`<br>• `Entrant`<br>• `CampsiteOwner` |

### Class: `QRCodeHandler`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Generates a QR code<br>• Decodes details from a scanned QR code<br>• Directs user to the campsite details that provides the option for the user to join the waiting list | • `Campsite`<br>• `WaitingList`<br>• `Entrant`<br>• `CampsiteOwner` |


### Class: `FirebaseDB`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Stores and retrieves campsite information<br>• Saves and updates reservation details<br>• Manages waiting list and data entrant registrations<br>• Stores and retrieves user profile information<br>• Synchronizes campsite availability and reservation status | • `Campsite`<br>• `Reservation`<br>• `Waitinglist`<br>• `Entrant`<br>• `Userprofile`<br>• `AvailabilitySchedule` |


### Class: `Entrant`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Maintains entrant information and associated user profile<br>• Joins or leaves campsite waiting lists<br>• Receives and responds to reservation invitations<br>• Selects available booking times after being chosen<br>• Tracks current reservations status | • `Userprofile`<br>• `Waitinglist`<br>• `Campsite`<br>• `Reservation`<br>• `Notification`<br>• `Availabilityschedule`<br>• `FirebaseDB` |


### Class: `CampsiteOwner`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Maintains campsite owner information and associated user profile<br>• Creates, edits, and manages campsite listings<br>• Sets campsite availability, booking capacity, and reservation rules<br>• Views waiting lists and monitors entrant registrations<br>• Reviews confirmed reservations and manages campsite bookings<br>• Uploads promotional images and manages campsite QR codes | • `UserProfile`<br>• `Campsite`<br>• `AvailabilitySchedule`<br>• `WaitingList`<br>• `Reservation`<br>• `ImageUpload`<br>• `OQCodehandler`<br>• `FirebaseDB` |


### Class: `Admin`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Maintains administrator information and associated user profile<br>• Reviews and manages user accounts and permissions<br>• Reviews campsite listings and removes inappropriate content<br>• Monitors reservations and waiting lines for policy violations<br>• Manages reported issues and enforces application rules | • `Userprofile`<br>• `Entrant`<br>• `CampsiteOwner`<br>• `Campsite`<br>• `Reservation`<br>• `WaitingList`<br>• `FirebaseDB` |


### Class: `UserProfile`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Stores user information such as user id, name, email, and contact details<br>• Maintains user account preferences and notification settings<br>• Associates users with their roles (entrant, campsite owner, or administrator)<br>• Allows users to view and update their profile information<br>• Maintains account information needed for reservations and campsite management | • `Entrant`<br>• `CampsiteOwner`<br>• `Admin`<br>• `Reservation`<br>• `Notification`<br>• `FirebaseDB` |


### Class: `ImageUpload`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Allows campsite owners to select and upload images for campsite listings<br>• Validates image file types and sizes before uploading<br>• Stores uploaded images and associates them with the correct campsite<br>• Retrieves campsite images for display in the application<br>• Allows campsite owners to replace or delete existing images | • `CampsiteOwner` <br>• `Campsite`<br>• `FirebaseDB` |


### Class: `Geolocation`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Stores geographical coordinates (latitude and longitude) for each campsite<br>• Associates location information with the correct campsite<br>• Allows users to view campsite locations on a map<br>• Calculates distances between user locations and campsites<br>• Supports searching for campsites based on geographical location | • `Campsite`<br>• `Entrant`<br>• `CampsiteOwner`<br>• `FirebaseDB` |



