# CRC Cards - Pixels (Updated)

## Class: Entrant
**Responsibilities:**
- Join waiting list for events via `EventFragment`
- Leave waiting list for events via `EventFragment`
- View available events on `DashboardActivity`
- Accept or decline lottery invitations via `NotificationFragment`
- Receive real-time notifications via `DashboardActivity`
- View notification history in `NotificationFragment`
- Manage profile and notification preferences in `ProfileFragment`
- View event registration history in `RegistrationHistoryFragment`

**Collaborators:**
- Event
- WaitingList
- Profile
- Notification
- DatabaseHandler
- QRCodeScanner

---

## Class: Organizer
**Responsibilities:**
- Create new events via `CreateEventFragment`
- Update event details via `CreateEventFragment` (Edit Mode)
- View and manage waiting lists via `WaitingListFragment`
- Initiate lottery drawing via `EventFragment`
- Send custom notifications to entrants (All, Selected, Cancelled) via `OrganizerNotificationDialog`
- Cancel entrants (remove from waitlist) via `WaitingListFragment`
- Export final entrant lists via `WaitingListFragment`
- View enrolled and cancelled participants

**Collaborators:**
- Event
- WaitingList
- WaitlistUser
- Notification
- DatabaseHandler
- ImageConversion

---

## Class: Administrator
**Responsibilities:**
- Remove events via `AdminEventFragment`
- Remove profiles via `AdminProfileFragment`
- Remove images via `AdminImageFragment`
- Browse all events, profiles, and images
- Review global notification logs via `AdminNotificationLogFragment`
- Manage app data integrity

**Collaborators:**
- Event
- Profile
- DatabaseHandler
- Notification
- Organizer

---

## Class: Event
**Responsibilities:**
- Store event details (title, description, dates, location, capacity, fee)
- Track registration period (start/end dates)
- Store organizer ID
- Store reference to poster image (Base64)
- Store QR code string
- Store event geolocation requirements

**Collaborators:**
- Organizer
- WaitingList
- QRCode
- DatabaseHandler

---

## Class: WaitingList
**Responsibilities:**
- Maintain list of `WaitlistUser` objects
- Track event ID and max waitlist size
- Execute lottery draw logic (`drawLottery`)
- Randomly select entrants based on capacity
- Update statuses of entrants (Waiting -> Selected)
- Trigger win/loss notifications upon draw

**Collaborators:**
- WaitlistUser
- DatabaseHandler
- Notification
- Event

---

## Class: WaitlistUser
**Responsibilities:**
- Store User ID within a specific waitlist
- Track lottery status (0: Waiting, 1: Selected, 2: Accepted, 3: Declined)
- Update status in database

**Collaborators:**
- WaitingList
- Profile
- DatabaseHandler

---

## Class: Profile
**Responsibilities:**
- Store user personal information (name, email, phone, gender)
- Store notification preferences (`notify` list)
- Store geolocation data (city, province)
- Store user role (entrant/organizer/admin)
- Store profile image (Base64)

**Collaborators:**
- Entrant
- DatabaseHandler
- AuthManager

---

## Class: Notification
**Responsibilities:**
- Model notification data (title, message, type, timestamp)
- Track read/unread status
- Store recipient and sender IDs
- Define notification types (LOTTERY_WIN, LOTTERY_LOSS, ADMIN_DELETE, etc.)

**Collaborators:**
- Entrant
- Organizer
- DatabaseHandler

---

## Class: DatabaseHandler
**Responsibilities:**
- Singleton repository for all Firestore operations
- Manage `AccountData`, `EventData`, `WaitListData`, `NotificationLogs` collections
- Handle real-time notification listeners
- Execute CRUD operations for Events and Profiles
- Handle atomic updates for waiting lists
- Send and log notifications

**Collaborators:**
- FirebaseFirestore
- Event
- Profile
- WaitingList
- Notification

---

## Class: QRCode
**Responsibilities:**
- Generate unique QR code strings for events
- Encode event ID and organizer ID into Base64 strings

**Collaborators:**
- Event
- ImageConversion

---

## Class: ScannerFragment (QRCodeScanner)
**Responsibilities:**
- Access device camera
- Scan QR codes
- Decode event information
- Navigate user to `EventDetailedFragment` upon successful scan

**Collaborators:**
- QRCode
- Event
- DatabaseHandler

---

## Class: ImageConversion
**Responsibilities:**
- Convert Bitmap images to Base64 strings for storage
- Convert Base64 strings to Bitmaps for display
- Handle image resizing and compression

**Collaborators:**
- Event
- Profile

---

## Class: AuthManager
**Responsibilities:**
- Wrapper for FirebaseAuth
- Manage current user session
- Handle sign-in and sign-out operations
- Provide access to current user's Profile object

**Collaborators:**
- Profile
- DatabaseHandler
- FirebaseAuth

---

## Class: SavingData
**Responsibilities:**
- Handle data export functionality
- Format user lists (Waitlist/Enrolled) into CSV
- Trigger system share sheet for exporting files

**Collaborators:**
- WaitlistUser
- Profile
- WaitingList

---

## Class: EventInvitation
**Responsibilities:**
- Model for binding an Event with a WaitlistUser status
- Used in `NotificationFragment` to display invitations

**Collaborators:**
- Event
- WaitlistUser