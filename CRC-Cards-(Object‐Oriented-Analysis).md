### Class: `Campsite`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds campsite data (title, description, price, capacity, rules)<br>• Links the campsite to its owner (ownerId) and its map location<br>• Holds the date ranges when the campsite is available (availabilitySchedule)<br>• Keeps the IDs of its promotional images and its reservations<br>• Keeps a running rating total and rating count, and works out the average rating | • `UserProfile`<br>• `LocationCoordinates`<br>• `EpochRange`<br>• `ImageUpload`<br>• `Reservation`<br>• `Rating`<br>• `CampsiteRepository` |

### Class: `CampsiteRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores campsites in the Firestore "campsites" collection (get, add, update and delete come from AbstractUserDataRepository)<br>• Gets all campsites, or only the campsites a given owner owns<br>• Saves an owner's edits in a transaction, merging added and removed images with the server's copy<br>• Removes a single image from a campsite (used by admins)<br>• Removes a campsite: takes it out of its lotteries (deleting any lottery left with no campsites), cancels its upcoming reservations, deletes its images and notifies the affected users<br>• Stores ratings under campsites/{id}/ratings and gets one user's rating or all ratings, newest first<br>• Adds, edits or deletes a rating and keeps the campsite's rating total and count in step<br>• Clears a review's comment but keeps its stars (admin removal of a bad review) | • `Campsite`<br>• `Rating`<br>• `AbstractUserDataRepository`<br>• `Lottery`<br>• `LotteryRepository`<br>• `Reservation`<br>• `ReservationRepository`<br>• `ImageRepository`<br>• `Notification`<br>• `NotificationRepository` |

### Class: `Rating`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds one user's rating of a campsite: stars (1.0 to 5.0 in half steps), an optional comment and when it was last made or edited<br>• Records the stay (date range) the rating is for<br>• Allows one rating per user per campsite; rating again replaces the old one (stored at campsites/{campsiteId}/ratings/{userId}) | • `Campsite`<br>• `UserProfile`<br>• `EpochRange`<br>• `CampsiteRepository`<br>• `ReservationRepository` |

### Class: `CampsiteFilter`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the filters an entrant has set: a location and search radius in km (default 50), a date range and a number of guests<br>• Reports whether any filter is turned on<br>• Keeps only the campsites that are within the radius, available for the whole date range and big enough for the guests (applyFilter)<br>• Works out the distance between two locations (distanceKm, Haversine formula) | • `Campsite`<br>• `LocationCoordinates`<br>• `EpochRange`<br>• `CampsiteSort` |

### Class: `CampsiteSort`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the chosen sort field (name, price or rating) and direction (ascending or descending)<br>• Sorts the campsite list (applySort), putting unrated campsites last when sorting by rating | • `Campsite`<br>• `CampsiteFilter` |

### Class: `LocationCoordinates`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds a latitude and longitude<br>• Stores a campsite's location and the centre point of a location filter<br>• Is the value shown and picked on the map by the LocationPicker screen | • `Campsite`<br>• `CampsiteFilter` |

### Class: `EpochRange`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds a start and end time in epoch milliseconds<br>• Represents a campsite's available dates, a reservation's stay, a lottery's booking period, the stay a rating is for and the date filter | • `Campsite`<br>• `Reservation`<br>• `Lottery`<br>• `Rating`<br>• `CampsiteFilter` |

### Class: `Reservation`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds reservation details: reservation ID and stay dates (timeRange)<br>• Links the booking to an entrant, a campsite and the lottery it came from<br>• Tracks its status: invited, accepted, cancelled by entrant or cancelled by owner (ReservationStatus)<br>• Builds a unique ID from the entrant, campsite and dates | • `UserProfile`<br>• `Campsite`<br>• `Lottery`<br>• `EpochRange`<br>• `ReservationRepository`<br>• `LotteryRepository` |

### Class: `ReservationRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores reservations in the Firestore "reservations" collection<br>• Gets every reservation an entrant has made, past and future<br>• Gives owners live updates of the reservations made for their campsites<br>• Finds a user's most recent finished stay at a campsite, used to check that they can rate it | • `Reservation`<br>• `AbstractUserDataRepository`<br>• `Campsite`<br>• `UserProfile`<br>• `Rating` |

### Class: `CalendarManager`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the user's reservations and the month being shown<br>• Moves to the next or previous month and gives the month's name and year<br>• Builds a 35-day month grid, marking today, filler days from other months and the reservations on each day | • `Reservation`<br>• `CalendarDay`<br>• `CalendarReservation` |

### Class: `Lottery`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds a lottery's settings: its campsites, booking time period, number of winners and waitlist capacity<br>• Holds its owners: the creator plus any owners who accepted an invite to join<br>• Tracks the registration deadline (no joining after it) and the booking deadline<br>• Tracks the entrants on the waiting list, whose count shows owners and entrants how full it is<br>• Tracks drawn winners who haven't booked yet (pending winners) and winners who have booked (confirmed) | • `Campsite`<br>• `UserProfile`<br>• `EpochRange`<br>• `Reservation`<br>• `LotteryRepository`<br>• `LotteryDraw` / `RedrawLottery` |

### Class: `LotteryRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores lotteries in the Firestore "lotteries" collection<br>• Gets the lotteries an owner runs, or the lotteries that include a given campsite<br>• Adds an entrant in a transaction, refusing if registration has closed or the waitlist is full; removes an entrant who leaves<br>• Saves an owner's setting changes without touching the entrant or winner lists, and refuses once registration has closed<br>• Books a winner's dates in one transaction: checks they are still a pending winner and booking is open, claims each day first-come first-served, saves the reservation and moves them to confirmed<br>• Handles a declined win by removing the user and asking for a redraw<br>• Removes a user, or a campsite, from a lottery without overwriting other changes | • `Lottery`<br>• `Reservation`<br>• `Campsite`<br>• `UserProfile`<br>• `AbstractUserDataRepository`<br>• `RedrawLottery` |

### Cloud Functions: `LotteryDraw` / `RedrawLottery`
| Responsibilities | Collaborators |
| :--- | :--- |
| • LotteryDraw runs once an hour and finds lotteries whose registration deadline has passed and that haven't been drawn yet<br>• Picks the set number of winners from the entrants at random and saves them as pending winners<br>• Notifies every entrant whether they won or lost (saved notification, plus a push if they turned notifications on); a winner's notification opens the booking screen<br>• RedrawLottery, called by the app when a winner declines, cancels, leaves or is deleted, tops the winners back up from the entrants not yet picked | • `Lottery`<br>• `Notification`<br>• `UserProfile`<br>• `LotteryRepository`<br>• `AbstractRepository` |

### Class: `Notification`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the message content, recipient, sender IDs and time sent<br>• Tracks whether the user has read or deleted it<br>• Holds the screen to open when it's tapped, taking the user straight to the action needed | • `UserProfile`<br>• `NotificationRepository` |

### Class: `NotificationRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores notifications in the Firestore "notifications" collection<br>• Gets a user's notifications, or all notifications (admin view)<br>• Marks a notification as read<br>• Sends a notification: saves it, then calls the sendPushNotification cloud function to push it to the user's device if they turned notifications on (or to every admin when it's addressed to "ADMINS") | • `Notification`<br>• `UserProfile`<br>• `AbstractUserDataRepository` |

### Class: `PushTokenManager`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Gets this device's Android ID, which is also the user's ID<br>• Registers the device with Firebase Cloud Messaging and saves its messaging ID to the user's profile so push notifications reach it | • `UserProfile`<br>• `StarsFirebaseMessagingService` |

### Class: `StarsFirebaseMessagingService`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Receives Firebase Cloud Messaging events on the device<br>• Passes a new or changed messaging ID to PushTokenManager to be saved | • `PushTokenManager` |

### Class: `QRCodeGenerator`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Builds the QR code contents for a campsite: a stars://campsite/{id} link<br>• Generates the QR code image for the owner to display and use for promotion | • `Campsite` |

### Class: `UserProfile`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds user information: ID (the device ID), name, email, phone number and profile picture<br>• Holds the user's role (Entrant, Owner or Admin) and whether they're banned from being an owner<br>• Holds the notification setting and the device's push messaging ID<br>• Holds display settings: theme, custom theme colour and background, and font size<br>• Keeps the IDs of the user's reservations | • `UserRepository`<br>• `Reservation`<br>• `ImageUpload`<br>• `Notification`<br>• `PushTokenManager`<br>• `ThemePresets` |

### Class: `UserRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores user profiles in the Firestore "users" collection<br>• Deletes a user's account: removes their chats and notifications, cancels their reservations, takes them out of lotteries (redrawing if they were a winner), removes their campsites and profile picture, and clears their details<br>• Bans an owner: removes their campsites, demotes them to Entrant, marks them as banned and notifies them<br>• Watches the current user's profile for live changes, so the app can react if the account is deleted<br>• Removes a user's document entirely | • `UserProfile`<br>• `AbstractRepository`<br>• `CampsiteRepository`<br>• `ReservationRepository`<br>• `LotteryRepository`<br>• `NotificationRepository`<br>• `ChatRepository`<br>• `ImageRepository` |

### Class: `ImageUpload`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds a reference to an uploaded image: its ID and download URL<br>• Is what a campsite's image IDs and a user's profile picture point to | • `ImageRepository`<br>• `Campsite`<br>• `UserProfile` |

### Class: `ImageRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Uploads an image file to Firebase Cloud Storage and saves its reference in the Firestore "images" collection<br>• Gets an image's download URL from its ID so it can be displayed<br>• Deletes an image from Cloud Storage and Firestore (safe if the file is already gone) | • `ImageUpload`<br>• `AbstractRepository`<br>• `Campsite`<br>• `UserProfile` |

### Class: `Chat`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds a conversation between two users (an entrant and an owner) and its messages<br>• Adds a message, dropping the oldest once there are more than 1000<br>• Builds a unique ID from the two users, so a pair of users only ever has one chat | • `Message`<br>• `UserProfile`<br>• `ChatRepository`<br>• `ChatLimits` |

### Class: `Message`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds one chat message: sender ID, text and time sent<br>• Builds a unique ID from the sender, text and time | • `Chat`<br>• `UserProfile` |

### Class: `ChatRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Stores chats in the Firestore "chats" collection<br>• Sends a message by appending it on the server so messages sent at the same time aren't lost, creating the chat if needed and trimming old history<br>• Gets all chats a user is in, or gets (or creates) the chat between two users<br>• Loads both participants' profiles and profile pictures for the chat screen | • `Chat`<br>• `Message`<br>• `UserProfile`<br>• `UserRepository`<br>• `ImageRepository`<br>• `AbstractUserDataRepository` |

### Class: `StarsPalette`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the named set of colours for one theme (background, surface, accents, highlight, confirm, cancel, etc.) | • `ThemePresets` |

### Class: `ThemePresets`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Holds the built-in themes: Legacy, Light, Dark, Nebula, Moonlight, Forest, Campfire, Dune, Protanopia, Deuteranopia and Tritanopia<br>• Finds a theme by the name saved in the user's profile, falling back to Legacy<br>• Builds a Custom theme from a colour the user picks, with a light or dark background | • `StarsPalette`<br>• `UserProfile` |

### Class: `AbstractRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Base class for every repository; holds the Firestore collection it works on<br>• Gets all documents, the documents where a field matches a value, or one document by ID<br>• Adds or updates a document, sending only the fields that changed since it was last read<br>• Deletes a document by ID<br>• Listens for live changes to the whole collection or to one document<br>• Asks the RedrawLottery cloud function to refill a lottery's winners | • `UniqueIdentifier`<br>• `AbstractUserDataRepository`<br>• `UserRepository`<br>• `ImageRepository`<br>• `RedrawLottery` |

### Class: `AbstractUserDataRepository`
| Responsibilities | Collaborators |
| :--- | :--- |
| • Base class for repositories whose data belongs to a user<br>• Requires a way to get all documents for a given user ID | • `AbstractRepository`<br>• `CampsiteRepository`<br>• `LotteryRepository`<br>• `ReservationRepository`<br>• `NotificationRepository`<br>• `ChatRepository` |