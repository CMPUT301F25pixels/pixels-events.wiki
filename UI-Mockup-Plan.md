# UI Storyboard - Event Lottery System Application

---

## Screen 1: Splash/Authentication Screen

**Purpose:** Initial app launch and device-based authentication

**UI Elements:**
- App logo and name
- Loading indicator
- Background image/gradient
- "Getting Started" or "Continue" button (if needed)

**User Actions:**
- Automatic device identification and authentication
- First-time users: redirect to profile setup
- Returning users: redirect to home screen

**Navigation:**
- → Screen 2 (First-time setup) OR Screen 3 (Home)

**Related CRC Classes:** DeviceIdentifier, Profile, FirebaseManager

**User Stories Covered:** US 01.07.01

---

## Screen 2: Profile Setup/Edit Screen

**Purpose:** Create or update user profile information

**UI Elements:**
- Profile picture placeholder/upload button
- Text input: Full Name (required)
- Text input: Email (required)
- Text input: Phone Number (optional)
- Toggle: Enable Notifications (default ON)
- Save button
- Cancel button (if editing)
- Delete Profile button (bottom, red text, edit mode only)

**User Actions:**
- Enter/edit personal information
- Upload profile picture (optional)
- Toggle notification preferences
- Save changes
- Delete profile (with confirmation dialog)

**Navigation:**
- → Screen 3 (Home) after save
- → Screen 3 (Home) on cancel
- → Screen 1 (Splash) after delete

**Related CRC Classes:** Profile, Entrant, ProfileRepository, Image

**User Stories Covered:** US 01.02.01, US 01.02.02, US 01.02.04, US 01.04.03

---

## Screen 3: Home Screen (Main Navigation)

**Purpose:** Central hub for all user activities

**UI Elements:**
- Top App Bar with:
  - App title/logo
  - Profile icon (top right)
  - Notification bell icon with badge (top right)
  - Admin icon (if admin role detected)
- Bottom Navigation Bar with tabs:
  - "Browse Events" (home icon)
  - "My Events" (ticket icon)
  - "QR Scanner" (QR icon)
  - "Organizer" (calendar icon, conditional)
- Main content area (changes based on selected tab)
- Floating Action Button (context-dependent)

**User Actions:**
- Navigate between main sections
- Access profile settings
- View notifications
- Quick access to QR scanner

**Navigation:**
- → Screen 4 (Browse Events tab content)
- → Screen 7 (My Events tab content)
- → Screen 10 (QR Scanner)
- → Screen 13 (Organizer Dashboard, if organizer)
- → Screen 2 (Profile via icon)
- → Screen 9 (Notifications via bell)
- → Screen 21 (Admin Dashboard, if admin)

**Related CRC Classes:** Entrant, Organizer, Administrator, Profile

**User Stories Covered:** All user stories (navigation hub)

---

## Screen 4: Browse Events Screen

**Purpose:** Display all available events entrants can join

**UI Elements:**
- Search bar at top
- Filter button (opens filter dialog)
- RecyclerView/List of event cards, each showing:
  - Event poster image (thumbnail)
  - Event name (bold)
  - Date and time
  - Location
  - Registration deadline
  - Spots available indicator
  - "Waiting List" badge (if already joined)
- Empty state message (if no events)
- Pull-to-refresh functionality

**User Actions:**
- Search events by name
- Filter events by date, location, category
- Tap event card to view details
- Pull down to refresh list
- Scroll through events

**Navigation:**
- → Screen 5 (Event Details) on card tap
- → Screen 6 (Filter Dialog) on filter button

**Related CRC Classes:** Event, Entrant, EventRepository, WaitingList

**User Stories Covered:** US 01.01.03, US 01.01.04

---

## Screen 5: Event Details Screen (Entrant View)

**Purpose:** Display comprehensive event information and allow entrants to join/leave waiting list

**UI Elements:**
- Scrollable content:
  - Event poster image (full width, hero image)
  - Event title (large, bold)
  - Organizer name
  - Date and time (with calendar icon)
  - Location (with map icon, tappable for map view)
  - Price/Cost
  - Registration period (start and end dates)
  - Event description (expandable)
  - Lottery selection criteria/guidelines
  - Waiting list status:
    - Total entrants on waiting list
    - Capacity (if limited)
    - "You are on the waiting list" (if joined)
- Action buttons (bottom):
  - "Join Waiting List" (primary button, green)
  - OR "Leave Waiting List" (secondary button, red outline)
  - OR "Accept Invitation" (if selected, primary green)
  - OR "Decline Invitation" (if selected, secondary red)
  - OR "Enrolled" (if accepted, disabled, grey)
- Back button (top left)
- Share button (top right)

**User Actions:**
- Read event details
- Join waiting list
- Leave waiting list
- Accept lottery invitation
- Decline lottery invitation
- View location on map
- Share event

**Navigation:**
- ← Screen 4 (Browse Events) on back
- → Screen 24 (Map View) on location tap
- → Screen 8 (My Events) after joining/accepting

**Related CRC Classes:** Event, Entrant, WaitingList, WaitingListRepository, InvitationManager, LocationService

**User Stories Covered:** US 01.01.01, US 01.01.02, US 01.05.01, US 01.05.02, US 01.05.03, US 01.05.04, US 01.05.05, US 01.06.02

---

## Screen 6: Filter Events Dialog

**Purpose:** Allow users to filter events based on preferences

**UI Elements:**
- Dialog overlay
- Filter options:
  - Date range picker (start and end date)
  - Location dropdown/autocomplete
  - Category checkboxes (if categories exist)
  - Availability toggle (only show events accepting entrants)
- "Apply Filters" button
- "Clear All" button
- "Cancel" button

**User Actions:**
- Select date range
- Choose location
- Select categories
- Apply or clear filters

**Navigation:**
- → Screen 4 (Browse Events) with filtered results

**Related CRC Classes:** Event, EventRepository

**User Stories Covered:** US 01.01.04

---

## Screen 7: My Events Screen

**Purpose:** Display entrant's event history and current registrations

**UI Elements:**
- Tabs/Segmented Control:
  - "Waiting List" (events joined, pending)
  - "Invited" (lottery winners, pending response)
  - "Enrolled" (accepted invitations)
  - "History" (declined/not selected)
- RecyclerView/List of event cards per tab, showing:
  - Event poster thumbnail
  - Event name
  - Date and time
  - Status badge (Pending, Invited, Enrolled, Not Selected, Declined)
  - Action button (context-dependent)
- Empty state for each tab

**User Actions:**
- Switch between tabs
- View event details
- Take actions on invitations
- Review history

**Navigation:**
- → Screen 5 (Event Details) on card tap

**Related CRC Classes:** Event, Entrant, Profile, WaitingList, InvitationManager

**User Stories Covered:** US 01.02.03

---

## Screen 8: My Events - Invited Tab Detail

**Purpose:** Show events where entrant won the lottery and needs to respond

**UI Elements:**
- Event cards with:
  - Event information
  - "Invitation" badge
  - Countdown timer (if invitation has expiry)
  - Two action buttons:
    - "Accept" (green)
    - "Decline" (red outline)

**User Actions:**
- Accept invitation
- Decline invitation
- View event details

**Navigation:**
- → Screen 5 (Event Details)
- Updates to "Enrolled" tab on accept
- Updates to "History" tab on decline

**Related CRC Classes:** InvitationManager, Event, Entrant, Notification

**User Stories Covered:** US 01.05.02, US 01.05.03

---

## Screen 9: Notifications Screen

**Purpose:** Display all notifications received by the user

**UI Elements:**
- Top App Bar with "Notifications" title
- RecyclerView/List of notifications:
  - Notification icon (based on type)
  - Notification title (bold if unread)
  - Message preview
  - Timestamp
  - Related event thumbnail (if applicable)
  - Unread indicator dot
- Swipe actions:
  - Swipe right: Mark as read
  - Swipe left: Delete
- "Mark All as Read" button
- Empty state ("No notifications")

**User Actions:**
- Read notifications
- Mark as read/unread
- Delete notifications
- Tap to view related event or invitation

**Navigation:**
- → Screen 5 (Event Details) if notification is event-related
- → Screen 8 (My Events - Invited) if invitation notification

**Related CRC Classes:** Notification, NotificationLog, Entrant

**User Stories Covered:** US 01.04.01, US 01.04.02

---

## Screen 10: QR Code Scanner Screen

**Purpose:** Scan promotional QR codes to view event details

**UI Elements:**
- Camera viewfinder (full screen)
- Scanning frame overlay (centered square/rectangle)
- Instructions text: "Point camera at QR code"
- Flash toggle button
- Close button (top left)
- Manual entry button (bottom): "Enter Event Code"

**User Actions:**
- Scan QR code with camera
- Toggle flash on/off
- Manually enter event code
- Close scanner

**Navigation:**
- → Screen 5 (Event Details) after successful scan
- → Screen 11 (Manual Entry Dialog) on manual entry button
- ← Screen 3 (Home) on close

**Related CRC Classes:** QRCodeScanner, QRCode, Event

**User Stories Covered:** US 01.06.01

---

## Screen 11: Manual Event Code Entry Dialog

**Purpose:** Allow users to manually enter event code if QR scan fails

**UI Elements:**
- Dialog overlay
- Text input: "Event Code"
- "Submit" button
- "Cancel" button
- Error message area (if invalid code)

**User Actions:**
- Enter event code
- Submit code
- Cancel

**Navigation:**
- → Screen 5 (Event Details) if valid code
- Shows error message if invalid

**Related CRC Classes:** Event, EventRepository

**User Stories Covered:** US 01.06.01

---

## Screen 12: Role Selection Dialog (First Time Setup)

**Purpose:** Allow users to select their role(s) in the app

**UI Elements:**
- Dialog overlay
- Title: "How will you use this app?"
- Role checkboxes (can select multiple):
  - "Join Events" (Entrant role) - default checked
  - "Organize Events" (Organizer role)
- "Continue" button
- Info text: "You can change this later"

**User Actions:**
- Select roles
- Continue to app

**Navigation:**
- → Screen 3 (Home) after selection

**Related CRC Classes:** Entrant, Organizer, Profile

**User Stories Covered:** General onboarding

---

## Screen 13: Organizer Dashboard

**Purpose:** Central hub for organizers to manage their events

**UI Elements:**
- Top App Bar: "My Organized Events"
- Floating Action Button: "+" (Create New Event)
- Tabs:
  - "Active Events"
  - "Past Events"
  - "Draft Events"
- RecyclerView/List of organizer's events showing:
  - Event poster thumbnail
  - Event name
  - Date and time
  - Registration status (Open, Closed, Drawing Complete)
  - Entrant count badge
  - Menu button (three dots) for quick actions
- Empty state with "Create Your First Event" prompt

**User Actions:**
- Create new event
- View event details
- Edit events
- View entrant lists
- Perform lottery draw
- Send notifications

**Navigation:**
- → Screen 14 (Create/Edit Event) on FAB or edit action
- → Screen 15 (Organizer Event Details) on event card tap
- → Screen 16 (Entrants List) via event menu

**Related CRC Classes:** Organizer, Event, EventRepository, WaitingList

**User Stories Covered:** US 02.01.01, US 02.01.04

---

## Screen 14: Create/Edit Event Screen

**Purpose:** Form for organizers to create or edit events

**UI Elements:**
- Scrollable form:
  - Event poster upload area (large, prominent)
    - Placeholder: "Tap to add poster"
    - Preview (if uploaded)
    - "Change Poster" button
  - Text input: Event Name (required)
  - Text area: Description (required)
  - Date/Time picker: Event Date(s) (required)
  - Location input with map picker
  - Text input: Price/Cost
  - Number input: Maximum Capacity
  - Date/Time picker: Registration Start Date (required)
  - Date/Time picker: Registration End Date (required)
  - Number input: Waiting List Limit (optional)
  - Toggle: Enable Geolocation Requirement
  - Text area: Lottery Selection Criteria
- Action buttons:
  - "Save as Draft" (secondary)
  - "Publish Event" (primary, green)
  - "Cancel"
- Validation indicators

**User Actions:**
- Fill in event details
- Upload/change event poster
- Set registration period
- Configure capacity and waiting list
- Enable/disable geolocation
- Save draft or publish
- Pick location on map

**Navigation:**
- → Screen 13 (Organizer Dashboard) on save/cancel
- → Screen 17 (QR Code Display) after publish
- → Screen 24 (Map Picker) for location selection

**Related CRC Classes:** Event, Organizer, EventRepository, Image, ImageRepository, QRCode, LocationService

**User Stories Covered:** US 02.01.01, US 02.01.04, US 02.02.03, US 02.03.01, US 02.04.01, US 02.04.02

---

## Screen 15: Organizer Event Details Screen

**Purpose:** Detailed view of event for organizer with management actions

**UI Elements:**
- Scrollable content:
  - Event poster (full width)
  - Event information (same as entrant view)
  - Statistics section:
    - Total entrants on waiting list
    - Selected entrants count
    - Enrolled entrants count
    - Cancelled entrants count
  - Status badges
- Action buttons section:
  - "View Waiting List" button
  - "View Selected Entrants" button
  - "View Enrolled Entrants" button
  - "View Cancelled Entrants" button
  - "Perform Lottery Draw" button (if registration closed, primary)
  - "Send Notification" button
  - "Edit Event" button
  - "View QR Code" button
  - "Export Enrolled List" button (if lottery complete)
- Floating menu button for additional actions

**User Actions:**
- View all entrant lists
- Perform lottery draw
- Send notifications to various groups
- Edit event details
- View/share QR code
- Export final lists

**Navigation:**
- → Screen 14 (Edit Event)
- → Screen 16 (Waiting List)
- → Screen 18 (Selected Entrants)
- → Screen 19 (Enrolled Entrants)
- → Screen 20 (Cancelled Entrants)
- → Screen 17 (QR Code Display)
- → Screen 23 (Send Notification)
- → Screen 25 (Lottery Draw Dialog)

**Related CRC Classes:** Event, Organizer, WaitingList, LotterySystem, Notification

**User Stories Covered:** US 02.02.01, US 02.05.02, US 02.06.01, US 02.06.02, US 02.06.03, US 02.07.01, US 02.07.02, US 02.07.03

---

## Screen 16: Waiting List Screen (Organizer View)

**Purpose:** Display all entrants on event's waiting list

**UI Elements:**
- Top App Bar: "Waiting List" with event name
- Total count banner: "X Entrants"
- Search bar
- Map view toggle button (top right)
- RecyclerView/List of entrants:
  - Profile picture (or initial avatar)
  - Name
  - Email
  - Join date/time
  - Location indicator (if geolocation enabled)
  - Menu button (three dots)
- Actions menu for each entrant:
  - "View Profile"
  - "Remove from List"
- "Send Notification to All" button (bottom)
- Export button

**User Actions:**
- View entrant details
- Remove entrants from waiting list
- View locations on map
- Send notification to all
- Search/filter entrants
- Export list

**Navigation:**
- → Screen 24 (Map View) on map toggle
- → Screen 23 (Send Notification)
- ← Screen 15 (Organizer Event Details) on back

**Related CRC Classes:** WaitingList, Entrant, Organizer, LocationService, Notification

**User Stories Covered:** US 02.02.01, US 02.02.02, US 02.07.01

---

## Screen 17: QR Code Display Screen

**Purpose:** Show event's QR code for sharing

**UI Elements:**
- Event poster thumbnail (top)
- Event name
- Large QR code (centered, scannable)
- Event code text (below QR)
- Action buttons:
  - "Share QR Code" (share as image)
  - "Download QR Code"
  - "Copy Event Code"
- Instructions text: "Share this code so people can join"
- Back button

**User Actions:**
- Share QR code via various apps
- Download QR code image
- Copy event code to clipboard

**Navigation:**
- ← Screen 15 (Organizer Event Details) on back
- Shares via system share sheet

**Related CRC Classes:** QRCode, Event

**User Stories Covered:** US 02.01.01

---

## Screen 18: Selected Entrants Screen

**Purpose:** Display entrants who won the lottery

**UI Elements:**
- Top App Bar: "Selected Entrants"
- Status summary banner:
  - Pending responses: X
  - Accepted: Y
  - Declined: Z
- RecyclerView/List of selected entrants:
  - Profile picture
  - Name
  - Email
  - Selection date
  - Status badge (Pending, Accepted, Declined)
  - "Cancel" button (for pending/accepted)
- "Send Reminder" button (bottom)
- "Draw Replacement" button (if declined exist)
- Export button

**User Actions:**
- View invitation status
- Cancel selected entrants
- Send reminder notifications
- Draw replacement entrants
- Export list

**Navigation:**
- → Screen 25 (Draw Replacement Dialog)
- → Screen 23 (Send Notification)
- ← Screen 15 (Organizer Event Details) on back

**Related CRC Classes:** Event, Entrant, InvitationManager, LotterySystem, Notification

**User Stories Covered:** US 02.05.03, US 02.06.01, US 02.06.04, US 02.07.02

---

## Screen 19: Enrolled Entrants Screen

**Purpose:** Display final list of entrants who accepted invitations

**UI Elements:**
- Top App Bar: "Enrolled Entrants"
- Total count banner: "X Enrolled"
- Search bar
- RecyclerView/List of enrolled entrants:
  - Profile picture
  - Name
  - Email
  - Phone (if provided)
  - Enrollment date
  - Menu button (three dots)
- Actions menu:
  - "View Profile"
  - "Cancel Enrollment"
- "Send Notification to All" button
- "Export as CSV" button (prominent)

**User Actions:**
- View enrolled entrants
- Cancel enrollments
- Send notifications
- Export final list as CSV
- Search entrants

**Navigation:**
- → Screen 23 (Send Notification)
- ← Screen 15 (Organizer Event Details) on back
- Triggers CSV download

**Related CRC Classes:** Event, Entrant, Organizer, Notification

**User Stories Covered:** US 02.06.03, US 02.06.04, US 02.06.05, US 02.07.02

---

## Screen 20: Cancelled Entrants Screen

**Purpose:** Display entrants who were cancelled or declined

**UI Elements:**
- Top App Bar: "Cancelled Entrants"
- Total count banner: "X Cancelled"
- RecyclerView/List of cancelled entrants:
  - Profile picture
  - Name
  - Email
  - Cancellation date
  - Reason badge (Declined, Cancelled by Organizer, No Response)
- "Send Notification to All" button
- Export button

**User Actions:**
- View cancellation history
- Send notifications to cancelled entrants
- Export list

**Navigation:**
- → Screen 23 (Send Notification)
- ← Screen 15 (Organizer Event Details) on back

**Related CRC Classes:** Event, Entrant, Organizer, Notification

**User Stories Covered:** US 02.06.02, US 02.07.03

---

## Screen 21: Admin Dashboard

**Purpose:** Central hub for administrators to manage the system

**UI Elements:**
- Top App Bar: "Admin Dashboard"
- Statistics cards:
  - Total Events
  - Total Users
  - Total Images
  - Flagged Content (with badge)
- Navigation cards/buttons:
  - "Browse All Events"
  - "Browse All Profiles"
  - "Browse All Images"
  - "Notification Logs"
  - "Reported Content"
- Search bar (global search)

**User Actions:**
- Access all management sections
- Search across system
- View statistics

**Navigation:**
- → Screen 22 (Admin Events List)
- → Screen 26 (Admin Profiles List)
- → Screen 27 (Admin Images Gallery)
- → Screen 28 (Notification Logs)

**Related CRC Classes:** Administrator, Event, Profile, Image, NotificationLog

**User Stories Covered:** US 03.04.01, US 03.05.01, US 03.06.01, US 03.08.01

---

## Screen 22: Admin Events Management Screen

**Purpose:** Browse and manage all events in the system

**UI Elements:**
- Top App Bar: "All Events" with search
- Filter/Sort options
- RecyclerView/List of all events:
  - Event poster thumbnail
  - Event name
  - Organizer name
  - Date and time
  - Status
  - Entrant count
  - Flag indicator (if reported)
  - Menu button (three dots)
- Actions menu:
  - "View Details"
  - "Remove Event" (red)
  - "Remove Organizer" (red)
  - "View Organizer Profile"

**User Actions:**
- Search events
- Filter/sort events
- View event details
- Remove events
- Remove organizers who violate policy
- Investigate reported content

**Navigation:**
- → Screen 5 (Event Details) in read-only mode
- Shows confirmation dialogs for removals
- ← Screen 21 (Admin Dashboard) on back

**Related CRC Classes:** Administrator, Event, Organizer, EventRepository

**User Stories Covered:** US 03.01.01, US 03.04.01, US 03.07.01

---

## Screen 23: Send Notification Dialog

**Purpose:** Compose and send notifications to entrants

**UI Elements:**
- Dialog overlay or full screen
- Recipient indicator: "To: [Group Name]" (e.g., "All Waiting List Entrants")
- Text input: Notification Title (required)
- Text area: Notification Message (required)
- Preview section
- Character count
- "Send" button (primary)
- "Cancel" button

**User Actions:**
- Compose notification
- Preview message
- Send notification
- Cancel

**Navigation:**
- ← Returns to previous screen after send
- Shows success/confirmation message

**Related CRC Classes:** Notification, Organizer, NotificationRepository

**User Stories Covered:** US 02.05.01, US 02.07.01, US 02.07.02, US 02.07.03

---

## Screen 24: Map View Screen

**Purpose:** Display entrant locations on a map or pick event location

**UI Elements:**
- Full-screen map
- Map controls (zoom, location, layers)
- Markers for entrant locations (clustered if many)
- Event location marker (different color/icon)
- Legend (if needed)
- Info popup on marker tap showing:
  - Entrant name (if entrants map)
  - Join date/time
- "Select Location" button (if location picker mode)
- Close button

**User Actions:**
- Pan and zoom map
- Tap markers for details
- Select location (if picker mode)
- View entrant distribution

**Navigation:**
- ← Returns to previous screen
- → Sends selected location back (if picker)

**Related CRC Classes:** LocationService, Entrant, Event

**User Stories Covered:** US 02.02.02, US 02.02.03

---

## Screen 25: Lottery Draw Dialog

**Purpose:** Configure and perform lottery draw

**UI Elements:**
- Dialog overlay
- Title: "Perform Lottery Draw"
- Information display:
  - Total entrants on waiting list: X
  - Event capacity: Y
- Number input: "Number of entrants to select" (default: capacity)
- Validation message (if number > waiting list)
- Checkbox: "Notify selected entrants immediately"
- Checkbox: "Notify non-selected entrants"
- "Start Draw" button (primary, green)
- "Cancel" button

**User Actions:**
- Set number of entrants to select
- Choose notification options
- Initiate lottery draw
- Cancel

**Navigation:**
- Shows loading/animation during draw
- Shows success dialog with results
- → Screen 18 (Selected Entrants) after completion

**Related CRC Classes:** LotterySystem, WaitingList, Event, Notification

**User Stories Covered:** US 02.05.02, US 02.05.01

---

## Screen 26: Admin Profiles Management Screen

**Purpose:** Browse and manage all user profiles

**UI Elements:**
- Top App Bar: "All Profiles" with search
- Filter options (Entrant, Organizer, Admin)
- RecyclerView/List of profiles:
  - Profile picture
  - Name
  - Email
  - Roles (badges)
  - Join date
  - Menu button (three dots)
- Actions menu:
  - "View Profile Details"
  - "Remove Profile" (red)
  - "View Event History"

**User Actions:**
- Search profiles
- Filter by role
- View profile details
- Remove profiles
- View user's event history

**Navigation:**
- Shows confirmation dialog for removals
- ← Screen 21 (Admin Dashboard) on back

**Related CRC Classes:** Administrator, Profile, ProfileRepository

**User Stories Covered:** US 03.02.01, US 03.05.01

---

## Screen 27: Admin Images Gallery Screen

**Purpose:** Browse and manage all uploaded images

**UI Elements:**
- Top App Bar: "All Images" with search
- Filter/Sort options:
  - Event Posters
  - Profile Pictures
  - Upload date
- Grid layout of image thumbnails:
  - Image thumbnail
  - Image type badge
  - Associated event/profile name
  - Upload date
  - Flag indicator (if reported)
  - Checkbox for selection
- Selection mode toolbar (when items selected):
  - Select all
  - Delete selected (red)
- Individual image actions (long press):
  - "View Full Size"
  - "View Associated Event/Profile"
  - "Remove Image" (red)

**User Actions:**
- Browse all images
- Search/filter images
- View full-size images
- Remove inappropriate images
- Bulk delete
- View associated content

**Navigation:**
- → Full-size image viewer
- → Associated event or profile
- ← Screen 21 (Admin Dashboard) on back

**Related CRC Classes:** Administrator, Image, ImageRepository

**User Stories Covered:** US 03.03.01, US 03.06.01

---

## Screen 28: Notification Logs Screen

**Purpose:** Review all notifications sent in the system

**UI Elements:**
- Top App Bar: "Notification Logs" with search
- Filter options:
  - Date range
  - Organizer
  - Event
  - Notification type
- RecyclerView/List of notification records:
  - Notification title
  - Sender (organizer name)
  - Event name
  - Recipient count
  - Send date/time
  - Delivery status
  - Expand arrow
- Expandable details:
  - Full message
  - Recipient list
  - Delivery status per recipient
- Export button

**User Actions:**
- Search notifications
- Filter by criteria
- View notification details
- Review delivery status
- Export logs

**Navigation:**
- → Expanded view for details
- ← Screen 21 (Admin Dashboard) on back

**Related CRC Classes:** Administrator, NotificationLog, Notification, NotificationRepository

**User Stories Covered:** US 03.08.01

---

## Screen 29: Confirmation Dialogs (Reusable)

**Purpose:** Confirm critical actions throughout the app

**UI Elements:**
- Dialog overlay with:
  - Title (e.g., "Delete Profile?")
  - Description/warning message
  - Icon (based on action severity)
  - Two action buttons:
    - "Cancel" (secondary)
    - Confirm action (primary, red for destructive)

**User Actions:**
- Confirm or cancel action

**Usage Examples:**
- Delete profile
- Remove from waiting list
- Cancel enrollment
- Remove event
- Delete image
- Leave waiting list
- Decline invitation

**Related CRC Classes:** All classes (cross-cutting concern)

**User Stories Covered:** Multiple (confirmation pattern)

---

## Screen 30: Loading/Success/Error States (Reusable)

**Purpose:** Provide feedback for async operations

**UI Elements:**

**Loading State:**
- Progress spinner
- Loading message
- Semi-transparent overlay

**Success State:**
- Success icon (checkmark)
- Success message
- "OK" or auto-dismiss

**Error State:**
- Error icon
- Error message
- "Retry" button
- "Cancel" button

**Usage Examples:**
- Uploading images
- Performing lottery draw
- Sending notifications
- Saving profile changes
- Loading event data

