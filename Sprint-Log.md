# Sprint 1
**Amy** 
- Kanban board/issues

**Kady**
- Kanban board/issues

# Sprint 2
**Amy**
- Model setup
- Firebase setup and integration
- Image uploader backend

# Sprint 3
**Amy**
- Further model redesigns and bug fixes

**Kady**
- Added Nav/host and basic page layout for campsites

**Kaiwen**
- Added displaying campsites in Firebase to the app
- Added the ability to search campsites
- Fixed typos in the CRC cards

**Cameron**
- Created deviceID system
- Created edit profile screen
- Added delete profile option
- Added forced sign up on first open

# Sprint 4
**Amy**
- More database tweaks/improvements
- CRC card update to reflect current state of model
- Designed and built campsite uploader 
- Designed and built lottery uploader 
- Added geolocation picker and image gallery components

**Cameron**
- Added settings screen with become owner and admin options (become admin will change in the future)
- Added User list screen for admins
- Added ban owner function to UserRepository and used it in admin user list screen
- Added delete user to Admin user list screen
- Created function with ban owner and remove campsite buttons to be implemented for Admins in expanded campsite screen
- Created the expanded campsite details screen with implemented admin ban and delete buttons, entrant join/leave lottery, and owner edit and view entrants buttons.
- Created the owner view entrant screen.
- Fixed image display bugs that crashed the app

**Jules**
- Created ReservationRepository with get/add/delete from database
- Created reservations calendar screen with placeholder graphics
- Created reservation details dialogue that redirects from the calendar screen
- Added button for the user to leave a reservation (deletes from database)
- Created generic "Loading..." text
- Created generic confirmation popup
- Added singleton object for global access to databaseRepository objects
- Created basic signaller to allow reservationRepository to notify the calendar display to recompose on reservation add/delete

**Kaiwen**
- Updated Campsite Search page
- Redesigned various buttons, search bar, consistent UI colors
- Made Firebase images display on Campsite cards
- Created UML class diagrams

**Anthony**
- Created OR code feature 
- Created separate OR code display screen
- Integrated the new screen into our existing navigation system
- Added a view QR code button to the campsite editing screen
- Implemented campsite ownership validation 
- Integrated campsite IDs into QR code generation
- Resolved merge conflicts in StarApp.kt and UpdateCampsiteScreen.kt
- Successfully built and launched the updated application 
- Created a plantUML class diagram documenting campsite management, lottery management, repositories, QR code components, calendar utilities and related UI components 
- Exported the diagram as an SVG and published it on GitHub wiki 

**Kady**
- Retouched Calendar 
- Overhauled Homescreen
- A little fixing stuff

# Sprint 5
**Amy**
- Added new issues to backlog
- Set up Firebase Functions integration
- Added Notifications to database
- Set up automatic lottery draw
- Enabled Push Notifications through Firebase Cloud Messaging
- Added notification toggle in profile settings

# Sprint 6
**Amy**
- Added notification logging for admins
- Fixed bugs relating to map rendering
- Added map/location screen for campsites
- Fixed multi-user editing bug with firebase
- Added missing file-header and Kdoc documentation

**Kaiwen**
- Added reviews and ratings:
- Entrants can post a rating and optionally a review/comment
- Admins can remove a rating or review
- Cleaned up some UIs
- Added search filter
- Added search sort
- Finished 6 backlog tasks in total
- Added bonus feature: 
- different themes for the app changes the color scheme
- Overhauled the Home UI
- Added tag searching
- Added colorblind themes
- Added app text resizing
- Added custom colorpicked theme
- Updated CRC cards

**Cameron**
- Added profile pictures.
- Found the problem with tests.
- Fixed not being banned if actively using app.
- Reused calendar to make an owner calendar with their campsites bookings.
- created a list of reservations for owners that can be sorted by status.
- Added a make admin button to user profile only for admins to see.
- Made the QR code screen, the policies screens, and some reservation screens look nice.
- Made a list of owned campsites.
- Owners can now send notifications and view their sent content.
- Added a rules printout in the booking page so that you need to hit confirm with the rules in your face.
- made notifications look a bit better.
- re-organized the owner Home Screen a bit since it was getting cramped.
- made delete user and ban owners remove everything including campsites and lottery entries. Sends notification when lottery deleted.
- added booking deadline.
- changed QR code scan to be directly from the campsites page.
- added a loading circle for all pages.
- fixed many bugs. (thanks claude).
- finished up the mockups and story boards.
- fixed and created tests.

**Kady**
- Added detailed user view
- Lottery winning notifications lead to accept/decline screen 
- Adding declining reservation
- Added reservation date selector and campsite selector for winning lottery 
- Adding making reservation from won lottery 
- Part of the colour refactor
- Creating a reservation sends you a notification
- Cancelling a reservation sends you a notification
- Reservation notifications allow you to download a csv of the reservation details
- Prevents user from reserving date a campsite was already reserved on
- Lottery can be redrawn
- Lottery is redrawn when someone declines
- Lottery owners can browse other owners to invite
- Lottery owners can send invite notification which can be accepted to join as an owner
- Notifications can be deleted
- Notifs to all admins only create one shared notif now
- Reservation creation screen displays booking deadline

**Anthony**
- Campsite QR code scanning using google code scanner
- Connected the QR scanner to campsite detail navigation
- Added 5 automated tests for QR code parsing 
- Implemented app policies and guidelines screen
- added settings nav, back button and automated UI test
- Updated the main campsite UML class diagram to reflect the current STARS application
- Added diagrams covering filtering, ratings, navigation, reservations, notifications, and repositories
- Documented architecture and design patterns and published everything to the GitHub wiki
- Updated part 4 UML diagrams with new class functions, lottery attributes and repo methods
- Fixed automated tests for app policies and settings, including navigation tags and repo dependecies
- ran automated tests

**Jules**
- Added messages list thats searchable by username
- Added user to user chats, entrants cannot message other entrants
- Added admin chat list to view and delete chats
- Users can now message another user from their profile screen
- Entrants should no longer be able to view the contact information of other entrants for privacy reasons
- Refactored name links and profile pictures into their own composable
- Made accent colour random based on id, so each user/camp etc will have a consistent accent colour