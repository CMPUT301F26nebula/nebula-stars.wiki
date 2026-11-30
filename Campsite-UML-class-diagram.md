
## Part 4 — Updated UML Class Diagrams

The diagrams below reflect the updated STARS application, including the repository architecture, campsite filtering and sorting, ratings, QR functionality, and related UI components.

### Campsite Filtering, Sorting, and Ratings
<img width="1200"  alt="23_Filtering_and_Ratings" src="https://github.com/user-attachments/assets/44e2990a-1b95-44fe-ae98-6a60d5e019a4" />

### Complete Campsite UML (Part 4)

<img width="1600"  alt="01_Campsite_UML_Part4" src="https://github.com/user-attachments/assets/c75bf34e-135a-4538-a93f-13bc45e11245" />

### Navigation and Settings (Part 4)
<img width="1200"  alt="22_Navigation_and_Settings" src="https://github.com/user-attachments/assets/bc967341-7b59-41a1-9074-790f2275ba66" />

### Additional Part 4 Architecture Diagrams

These diagrams provide focused views of the relationships between the application's repositories, reservations, lottery functionality, and notifications.

#### Notifications and Lottery

<img width="2366" height="668" alt="20_Notifications_and_Lottery" src="https://github.com/user-attachments/assets/86d244a7-a88d-4747-9c95-0fe8e56bd7ae" />


#### Reservations and Owners
<img width="2639" height="442" alt="21_Reservation_and_Owner" src="https://github.com/user-attachments/assets/2b829106-fe86-4512-af2e-2c8bdd935bd2" />



#### Repository Architecture

**User Repository**

<img width="755" height="435" alt="04_UserRepository" src="https://github.com/user-attachments/assets/b7a3a8dc-5883-4851-ad32-83f3c9e855b4" />

**Reservation Repository**

<img width="759" height="315" alt="07_ReservationRepository" src="https://github.com/user-attachments/assets/96524e65-a4c4-4815-b435-99b72e0f87db" />



### Part 4 — UML Addendum (Latest Code Updates)

The following diagrams supplement the existing UML images with changes made during the final development sprint.

#### Lottery Model Update

```mermaid
classDiagram
    class Lottery {
        +bookingDeadline: Long
    }
```

The `bookingDeadline` attribute is a `Long` with a default value of `-1` in `Lottery.kt` on the `dev` branch.

#### Lottery Repository — New Functions

```mermaid
classDiagram
    class LotteryRepository {
        +joinLottery(lotteryId: String, userId: String) Boolean
        +leaveLottery(lotteryId: String, userId: String) Unit
        +acceptWinAndBook(lotteryId: String, reservation: Reservation) AcceptOutcome
        +updateSettings(lottery: Lottery) Boolean
        +removeUser(lotteryId: String, userId: String) Unit
        +removeCampsiteFromLottery(lotteryId: String, campsiteId: String) Unit
        +declineWin(lotteryId: String, userId: String) Unit
    }

    class AcceptResult {
        <<enumeration>>
        CONFIRMED
        NOT_PENDING
        DATES_TAKEN
    }

    class AcceptOutcome {
        +result: AcceptResult
        +takenDays: Set~Long~
    }

    LotteryRepository ..> AcceptOutcome : returns
    AcceptOutcome --> AcceptResult : contains
```

`joinLottery`, `acceptWinAndBook`, `updateSettings`, `removeUser`, `removeCampsiteFromLottery`, and `declineWin` are Kotlin suspend functions. `AcceptResult` and `AcceptOutcome` are declared types associated with the lottery repository.

#### Additional Repository and Utility Functions

```mermaid
classDiagram
    class CampsiteRepository {
        +saveOwnerEdits(campsite: Campsite, addedImages: List~String~, removedImages: List~String~) Unit
        +removeImage(campsiteId: String, imageId: String) Unit
    }

    class ChatRepository {
        +sendMessage(chat: Chat, message: Message) Unit
    }

    class CalendarReservation {
        -dateKey(cal: Calendar) Int
    }
```

`saveOwnerEdits` is a Kotlin suspend function. `dateKey` is private.

#### Additional Top-Level Functions

```mermaid
classDiagram
    class LoadingContentPlaceholderKt {
        +LoadingCircle(modifier: Modifier) Unit
    }

    class UpdateLotteryScreenKt {
        +scaleToFitWidth(designWidth: Dp) Modifier
    }
```

`LoadingCircle` is a top-level `@Composable` function with a default modifier of `Modifier.fillMaxSize()`. `scaleToFitWidth` is a top-level extension function on `Modifier`. These file-level functions are grouped into UML elements for documentation purposes.
  

### Part 4 — Architecture and Design Patterns

**Repository Pattern:** STARS separates data-access operations from UI components. Repositories such as `CampsiteRepository`, `LotteryRepository`, `UserRepository`, and `ReservationRepository` manage the application's data.

**Inheritance and Code Reuse:** Repository classes reuse functionality from shared abstract repository classes, including common data retrieval and update operations.

**Separation of Concerns:** Data models such as `Campsite`, `Lottery`, `Reservation`, and `UserProfile` represent application data, while Jetpack Compose screens handle presentation and user interaction.

**Dependency Relationships:** UI screens depend on repositories to retrieve and modify data. The UML diagrams show these dependencies using dashed arrows.

**Component-Based UI:** Reusable Jetpack Compose functions help separate interface responsibilities across screens, dialogs, and shared components.

These architectural approaches improve organization, maintainability, and code reuse.


### Original Campsite UML (Part 3)

<img width="1600" alt="CampsiteUML" src="https://github.com/user-attachments/assets/66d6291a-ae07-4624-8279-61a59fd05b34" />


### Overview :

-This UML diagram documents the campsite management components of the STARS android application! 

-It includes campsite and lottery data models, firebase repositories, QR code generation, image management, location selection, calendar utilities and related jetpack compose UI components

-The diagram shows the attributes, methods, and relationships between these components. jetpack compose functions are represented as UML elements for documentation purposes 

* **UserProfile**

  <img width="1251" height="695" alt="UserProfile" src="https://github.com/user-attachments/assets/69758fe0-4277-4473-bc10-663a600125fc" />

* **ProfileScreen**

  <img width="1101" height="508" alt="ProfileScreen" src="https://github.com/user-attachments/assets/a1df0cfb-aed9-4c1c-b353-d31f9a07d4c8" />

* **UserRepository**

  <img width="1200" height="707" alt="UserRepository" src="https://github.com/user-attachments/assets/8d623969-ba90-464e-b500-bb53d4efa623" />

* **AdminViewUserProfiles**

  <img width="982" height="683" alt="AdminViewUserProfiles" src="https://github.com/user-attachments/assets/860113b7-7ed2-46f3-aa5a-1607e4a22022" />

* **Reservation**

  <img width="978" height="458" alt="Reservation" src="https://github.com/user-attachments/assets/b433b5b4-a80c-49a9-9d9a-dfedb5cb1e91" />

* **ReservationRepository**

  <img width="1001" height="602" alt="ReservationRepository" src="https://github.com/user-attachments/assets/1c02b160-d094-4e3c-95ce-fe9dd5ad9d61" />

* **ReservationList**

  <img width="1035" height="572" alt="ReservationList" src="https://github.com/user-attachments/assets/8f21b957-1ff9-410b-9c19-ec4c003e8984" />

* **ReservationCalendarScreen**

  <img width="1009" height="782" alt="ReservationCalendarScreen" src="https://github.com/user-attachments/assets/95a2b5ea-d350-4d84-a572-b7999f47ef3e" />

* **ReservationDetails**

  <img width="1062" height="724" alt="ReservationDetails" src="https://github.com/user-attachments/assets/d3d6e980-4570-4a3e-9d29-c989714cadb1" />

* **NotificationsScreen**

  <img width="943" height="392" alt="NotificationsScreen" src="https://github.com/user-attachments/assets/e22990b3-20c9-492f-b231-5c0c2282a2c3" />

* **SettingsScreen**

  <img width="836" height="571" alt="SettingsScreen" src="https://github.com/user-attachments/assets/3de80be3-41ee-4a8d-ac91-bcdb81092d44" />

* **MainActivity**

  <img width="710" height="357" alt="MainActivity" src="https://github.com/user-attachments/assets/7b6fa421-4691-41db-88b4-f312e277ae1d" />

* **StarsApp**

  <img width="684" height="816" alt="StarsApp" src="https://github.com/user-attachments/assets/de1df4a4-68a6-4178-a625-72eaf5d50412" />

* **HomeScreen**

  <img width="1008" height="595" alt="HomeScreen" src="https://github.com/user-attachments/assets/1077f337-542f-4416-9840-ae1e1210c785" />

* **DebugReservationCreator**

  <img width="804" height="406" alt="DebugReservationCreator" src="https://github.com/user-attachments/assets/f95e6dbb-cb08-4985-a7c2-b64d5ec6ac64" />

* **Signaller**

  <img width="764" height="557" alt="Signaller" src="https://github.com/user-attachments/assets/44552810-fb89-4044-80a6-1251393e0e08" />

* **ConfirmationDialog**

  <img width="699" height="452" alt="ConfirmationDialog" src="https://github.com/user-attachments/assets/8590c897-8123-4624-bda2-3e057964527f" />

* **NanpVisualTransformation**
  
  <img width="814" height="662" alt="NanpVisualTransformation" src="https://github.com/user-attachments/assets/7db2a52c-1664-429b-830a-42e958b7fa9d" />
