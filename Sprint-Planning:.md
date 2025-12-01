# Week 1 (Oct 23-30):
* Create all class based on CRC cards
* Add basic methods (getters, setters, etc.)
* Add obvious attributes
* Understand underlying approach before beginning ticket work 

## Assignees
### Marcus
1. User class
2. Entrant class (deprecated)

### Ritvik
1. Admin
2. FirebaseManager Class

### Michael
1. WaitingList class
2. LotterySystem class

### Ebuka
1. Event Class
2. Organizer Class

### Moffat
1. Notification Class

### Erik
1. QRCodeManager

***
# Week 2 (Oct 31-Nov 7):
* Begin ticket work
* Implement basic user feature
* priorities cohesion between tickets, so that all tickets build on top  of one another

## Assignees
### Marcus
1. Delete user profile
2. Notification opt out
3. Lottery Info
4. Admin view/delete organizers

### Ritvik
1. Admin Browse Events
2. Admin Browse Users
3. Admin Delete Events
4. Admin Delete Users

### Michael
1. Entrant join waiting list
2. Entrant leave waiting list
3. Entrant see available events
4. Organizer view list of chosen entrants (TODO)

### Ebuka
1. Organizer Create Event
2. Organizer View Event
3. Organizer Enable GeoLocation Requirement (event boolean only)
4. Organizer Set Registration Active Period for Event

### Moffat
1. Notification sent by Organizer
2. Notifications sent to winners and losers of the lottery

### Erik
1. QRcode view events
2. Login page 
3. Identify user by device
4. Edit user profile
5. Built UI for welcome & attendee page


***
# Week 3 (Nov 7-14):
* Address TA feedback
* Complete all in-progress or incomplete PP3 tickets
* (Less productive because of reading week) 

## Assignees
### Marcus
1. Continued testing 'browse/remove organizers'
2. Added app icon

### Erik
1. Created search feature for events in attendee/organizer/admin, added icons, added filter, updated all UI for all(organizer, attendee, and admin)
2. Unified all UI to use header/footer and fragments.
3. Created event Adapter and spent lots of time on UI and general bug fixes

### Michael
1. Created entrant's view of viewing history of events
2. Created entrants being able to accept event invitations
3. Started entrants being able to decline event invitations

### Ebuka
1. Organize View Events


***
# Week 4 (Nov 14-21):
* Work on remaining tickets
* Validate completeness of tickets in 'Done'
* Demo'd progress on final product
* 

## Assignees
### Marcus
1. Finished organizer work
2. Allow image browsing
3. Admin delete images
4. Resolved issue with poster NPR

### Erik
1. Updated search function
2. General bug fixes

### Michael
1. Finished entrants being able to decline event invitations
2. Worked on integrating systems and separate parts
3. Started integrating organizers selecting entrants into the system

### Ebuka
1. Organizer Edit Events
2. Organizer generate QR code
3. Organizer view waiting list
4. Organizer View Entrant Map


***
# Week 5 (Nov 22-30):
* Complete all tickets
* Validate completeness of tickets in 'Done'
* Prepare for demo
* Review deliverables for PP4
* Unit tests + docs

## Assignees
### Marcus
1. Completed assigned tickets
2. Completed docs
3. Fixed location NPR and other bug fixes
4. UI mockups + storyboard
5. Hid admin to non-admins

### Erik
1. Added tags to firebase. Organizer can create tags or select existing ones for event
2. Added filter by tags for attendee, and attendee can filter events by if they joined the waitlist or if they were accepted to the event
3. Updated Admin UI(for browsing events) converted activities to fragments for some, added toolbar and header for admin panel.
4. Fixed UI for edit/delete icons for event being visible for attendee and admins instead of organizer
5. Updated the event detail UI. Made it so attendee can join/leave events waitlist.
6. Refractored code for live data for events
7. Added filter for organizer to be able to filter by user being in the waitlist/accepted/joined waitlist
8. Refactored lottery to be able to draw/redraw attendees
9. Finished half/remaining code for state of attendee in event such as joining/leaving/rejoining/leaving/canceling events.

### Moffat
1. WIN/LOSE lottery notification after the Lottery system runs
2. Organizer is fully able to send notifications to the 4 states
3. Pop up notifications are received
4. ACCEPTING and DECLINING the event sign up when they accept their offers

### Michael
1. Finished allowing the organizer to sample entrants
2. Organizer cancelling entrants
3. Unit tests and intent tests
4. Refactoring broken/buggy code with system flow

### Ebuka
1. Allowed Organizer to delete events
2. Troubleshot organizer map errors
3. UML Diagram
4. Attendee Events Troubleshooting