
### Class: `Campsite`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds campsite data (title, price, capacity, cancellation policy, rules)<br>• Associate the campsite with its owner and geolocation <br>• Manage promotional imagery and QR access codes<br>• Manage booking availability and active waiting lists | • `Reservation`<br>• `Lottery`<br>• `CampsiteRepository`<br>• `AvailabilitySchedule`<br>• `QRCodeHandler`<br>• `UserProfile`<br>• `ImageUpload`<br>• `Geolocation` |

### Class: `CampsiteRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores Campsite data in database<br>• Gets, creates, and updates Campsite entries in database <br>| • `Campsite`<br>• `Lottery`<br>• `PoolingSystem`<br>|

### Class: `Reservation`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores reservation details (reservation ID, scheduled time/date)<br>• Link the booking to a specific campsite and entrant/user<br>• Tracks and updates invite status (invited, accepted/declined, cancelled, etc)<br>• Allows campsite owner to access the final list of reservations | • `Campsite`<br>• `PoolingSystem`<br>• `Notification`<br>• `AvailabilitySchedule`<br>• `LotteryRepository`<br>• `UserProfile`<br>|

### Class: `Lottery`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Tracks entrants that are interested in reserving a campsite<br>• Tracks the registration timeframe (cannot join waitlist after a certain block of time)<br>• Provide entrants to the pooling system<br>• Provide total number of waiting entrants to campsite owner | • `Campsite`<br>• `PoolingSystem`<br>• `AvailabilitySchedule`<br>• `LotteryRepository`<br>• `UserProfile`<br>|

### Class: `LotteryRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores Lottery info in database<br>• Gets, updates, and deletes Lottery Info <br>| • `Lottery`<br>• `Reservation`<br>• `Pooling System`<br>|

### Class: `PoolingSystem`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Receives all entrants from WaitingList and selects _N_ randomly based on capacity <br>• Sends reservation invites to the chosen entrants<br>• Ensures all available slots are full (i.e. if an entrant declines, pick another entrant)| • `Reservation`<br>• `Lottery`<br>• `Notification`<br>• `LotteryRepository`<br>• `CampsiteRepository`<br>• `UserProfile` |

### Class: `Notification`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds message content (title, body, timestamp, recipient)<br>• Sends alerts (push, in-app, or system notices) to the user's device/profile | • `PoolingSystem`<br>• `Reservation`<br>• `LotteryRepository`<br>• `UserProfile` |

### Class: `AvailabilitySchedule`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Maintains a calendar view of availability for their campsite set by campsite owner<br>• Displays open dates and booking slots for entrants<br>• Allows chosen entrants to select which timeslot they would like to reserve on a first-come first-serve basis<br>• Updates slot status (open, booked/full)| • `Campsite`<br>• `Reservation`<br>• `PoolingSystem`<br>• `Lottery`<br>•`FirebaseDB`<br>• `Entrant`<br>• `CampsiteOwner` |

### Class: `QRCodeHandler`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Generates a QR code<br>• Decodes details from a scanned QR code<br>• Directs user to the campsite details that provides the option for the user to join the waiting list | • `Campsite`<br>• `Lottery`<br>• `Entrant`<br>• `CampsiteOwner` |


### Class: `UserProfile`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Stores user information such as user id, name, email, permission level (Entrant, Owner, Admin) and contact details<br>• Maintains user account preferences and notification settings<br>• Associates users with their roles (entrant, campsite owner, or administrator)<br>• Allows users to view and update their profile information<br>• Maintains account information needed for reservations and campsite management | • `Reservation`<br>• `Notification`<br>• `UserRepository` |

### Class: `UserRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores User Profile data and settings in database<br>• Gets, creates, and updates User entries in database <br>| • `UserProfile`<br>• `WaitingList`<br>• `CampsiteRepository`<br>• `PoolingSystem`<br>|


### Class: `ImageUpload`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Allows campsite owners to select and upload images for campsite listings<br>• Validates image file types and sizes before uploading<br>• Stores uploaded images and associates them with the correct campsite<br>• Retrieves campsite images for display in the application<br>• Allows campsite owners to replace or delete existing images | • `CampsiteOwner` <br>• `Campsite`<br>• `ImageRepository` |

### Class: `ImageRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores Image references in database<br>• Uploads images to Cloud Storage <br>| • `ImageUpload`<br>• `Campsite`<br>|

### Class: `Notification`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Sends messages to users<br>• Navigates user directly to required actions<br>| • `NotificationRepository` <br>• `UserProfile`<br> |

### Class: `NotificationRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores Notification references in database<br> • Sends push notifications<br>| • `Notification`<br>• `UserRepository`<br>|


### Class: `Geolocation`
 | Responsibilities | Collaborators |
 | :--- | :--- |
 | • Stores geographical coordinates (latitude and longitude) for each campsite<br>• Associates location information with the correct campsite<br>• Allows users to view campsite locations on a map<br>• Calculates distances between user locations and campsites<br>• Supports searching for campsites based on geographical location | • `Campsite`<br>• `UserProfile`<br>• `CampsiteRepository` |



