<img width="500" height="375" alt="image" src="https://github.com/user-attachments/assets/9ce3bd81-79e5-43e5-b070-1d0e38d88cd4" />

### User

This is the abstract parent class that represents any system user. It defines common attributes such as name, email, and device ID and supports generic profile operations like update and delete. 

Collaborates with:
* FirebaseManager because all user data (profiles, roles, and activity) must be stored and retrieved from the database. 
* Also serves as a superclass for Entrant, Organizer, and Admin.

<img width="500" height="465" alt="image" src="https://github.com/user-attachments/assets/464d828c-7044-42b9-bea7-c03e3e841597" />

### Entrant

This class represents a participant who joins event waiting lists, receives lottery results, and manages their participation history. Entrants interact with events primarily through registration and notifications.

Collaborates with:
* Event because Entrants join or leave its waiting list.
* WaitingList because it manages the entrant’s inclusion and removal from an event’s queue of interested participants.
* Notification since it is used to deliver lottery results, registration confirmations, or reminders to entrants.

<img width="500" height="485" alt="image" src="https://github.com/user-attachments/assets/25cc4a89-9ea7-472a-8bda-e2a93d3c98d4" />

### Organizer 

The organizer class represents a user responsible for creating, managing, and overseeing events within the system. Organizers handle the administrative side of event management from defining event details and uploading posters to initiating the lottery draw and communicating with selected entrants. They ensure that events run smoothly and that the lottery process is fair and transparent.

Collaborates with:

* Event since organizers create and own events, defining their details, schedule, and capacity.

* WaitingList since it provides access to the pool of entrants interested in the event, which the organizer manages.

* Notifications are used to send updates or lottery results to entrants, maintaining communication throughout the event lifecycle.

* LotterySystem will execute the random selection process to choose participants fairly and manage replacements when cancellations occur.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/60476892-aa3a-4267-a497-440d1bec37d3" />

### Admin

Admins moderate all app content including removing users, events, and images that violate community or platform guidelines. They also review notification and activity logs to ensure fairness, transparency, and appropriate system use.

Collaborates with:

* Event since Admins can browse, review, and remove inappropriate or outdated events.

* User because Admins may delete user accounts that violate policy or manage access privileges.

* Notifications since Admins review message logs to verify proper communication between organizers and entrants.

* FirebaseManager because it provides access to all stored system data and logs, allowing admins to execute moderation actions.

* Organizer since Admins may communicate directly with organizers for policy enforcement or event review.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/e0b42ceb-77bb-42e8-b637-e8a78d1655d0" />

### WaitingList

The WaitingList class represents the collection of entrants who have expressed interest in participating in a particular event. It acts as a dynamic data structure that supports adding, removing, and tracking entrants while maintaining real-time updates on the number of participants. This class also serves as the entrant pool from which the LotterySystem randomly selects participants to attend the event once registration closes.

Collaborates With:

* Event since each waiting list is directly associated with a specific event, serving as its pool of interested entrants.

* Entrant because the individual participants stored in the waiting list, who may later be drawn for event participation.

* LotterySystem will use the waiting list as the input source for random selection and manages updates when entrants are chosen or replaced.

* FirebaseManager handles data persistence and synchronization, ensuring the waiting list remains consistent across user devices and real-time updates in Firebase.

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/b3d9ba87-ca92-4034-95b2-117de1b65b9a" />

### Event

The Event class serves as the central entity in the application, representing the community activities or programs that organizers create and entrants register for. It encapsulates all essential event information such as the title, description, date, capacity, and location, along with registration start and end times. The class also acts as a bridge between organizers, entrants, and system services, holding references to related objects such as the waiting list, QR code, and selected attendees.

Collaborates with:

* Organizer since each event is owned and managed by an organizer who defines its details and oversees the entire registration process.

* WaitingList will store the entrants interested in attending and provides the participant pool for the lottery.

* QRManager handles generating and scanning QR codes that link users directly to the event’s details page.

* FirebaseManager manages real-time storage and retrieval of event data, such as registration windows, capacity, and participant updates.

* LotterySystem conducts random selection of entrants from the waiting list once registration closes and manages replacements if needed.

<img width="500" height="400" alt="image" src="https://github.com/user-attachments/assets/8410cec2-9818-4914-8cf0-bc4586d52f46" />

### Notification

The Notification class manages all communication between the system and its users. It represents messages such as lottery results, event updates, and reminders that are sent to entrants and organizers. Each notification contains content, delivery information, and timestamps to ensure reliable and traceable communication. This class also supports user preferences for enabling or disabling notifications, promoting accessibility and user control.

Reasoning for Collaborators:

* Entrant is primary recipient of messages such as lottery outcomes, registration confirmations, or reminders.

* Organizer is the sender of updates or announcements related to event logistics and participant status.

* LotterySystem generates automatic notifications following lottery draws to inform users of their selection status.

* FirebaseManager ensures notifications are stored, timestamped, and synchronized across devices through real-time database updates.

<img width="500" height="410" alt="image" src="https://github.com/user-attachments/assets/644db4c0-2730-461a-8141-e0fc3518312a" />

### LotterySystem

The LotterySystem class is responsible for executing the random selection process that ensures fairness in event registration. It randomly samples entrants from a waiting list once the registration period closes, managing both the initial selection and subsequent replacements if participants decline or cancel their invitations. The class acts as the bridge between the waiting list, event organizers, and entrants, ensuring transparent and automated participant selection.

Collaborates with:

* Entrant will represent the pool of potential participants being randomly selected or replaced during the lottery process.

* WaitingList provides the list of entrants that the lottery operates on to generate fair outcomes.

* Event supplies event context such as capacity and registration window, and receives final selection results for confirmation by the organizer.

<img width="500" height="410" alt="image" src="https://github.com/user-attachments/assets/17ce03f8-05bb-4285-9491-bd579034d622" />

### QRManager

The QRManager class manages the generation and interpretation of QR codes within the Event Lottery System. It enables organizers to create unique scannable codes for each event and allows entrants to quickly access event details or join the waiting list by scanning them. This class bridges the gap between physical event promotion and digital registration, improving accessibility and convenience for users.

Collaborates with:

* Entrant scans QR codes to navigate directly to event details or join the waiting list without manual searching.

* Organizer generates and shares QR codes for event promotion, enabling quick and easy event access.

* Event since the encoded source of information within the QR code, linking directly to event details and registration endpoints.

<img width="500" height="475" alt="image" src="https://github.com/user-attachments/assets/04986d65-5947-4e2f-8aaf-7218a27e6d59" />

### FirebaseManager

The FirebaseManager class serves as the system’s central data access and persistence layer. It is responsible for storing, retrieving, and updating all event, user, and waiting-list data within Firebase. This class ensures that all information such as entrant activity, event updates, and notifications remain synchronized across devices in real time. It abstracts the complexity of database operations, allowing other classes to focus on their domain logic while maintaining consistent and reliable data handling.

Collaborates with:

* Entrant stores entrant profiles, waiting-list participation, and event history.

* Organizer persists event details, registration periods, and capacity updates created by organizers.

* Admin provides access to system-wide data for moderation and auditing activities.

* Event handles event creation, updates, and attendee lists in real time.

* WaitingList manages storage and retrieval of entrant pools associated with each event.

* Notification logs messages, timestamps, and delivery statuses for all communications.

* User supports general operations for all user data across roles.