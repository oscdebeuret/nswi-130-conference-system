---
title: CON – Conference Management System
course: NSWI130 Software System Architectures
team:
  - Viktorija Panovska
  - Irene Diego
  - Mukhiddin Khalimetov
  - Aitor Pascual
---
# Description
CON is a web platform for organizing and attending conferences. Organizers create conferences, book venues for them and build the event schedule. Attendees buy tickets, reserve seats at workshops with limited capacity and view the conference schedule. Speakers see the conferences they have been booked for and the events where they will speak. The system relies on an external payment processor for ticket and venue payments and on an email server for confirmations and notifications.

# Features and responsabilities
### Core feature 1: purchasing conference tickets
- Responsible: Mukhiddin Khalimetov

> [!note] User story
> As an attendee, I want to buy tickets for a conference online so that I can attend it and receive my tickets in my account and by email.
#### Feature breakdown
 1. The attendee logs into their account on the platform.
 2. The attendee is presented with a catalog of conferences they can search through.
 3. The attendee selects a conference and is shown the conference details.
 4. The attendee selects a ticket type (e.g. standard, VIP, 1 day, 3 day...)
 5. The ticket is put in the user's shopping basket.
 6. The attendee selects "purchase everything in the basket".
 7. The attendee enters payment information (or they choose to autofill the information from a previous payment).
 8. The payment is processed
 9. The attendee receives a confirmation of payment both on the platform and by email (or an error message if the payment failed).
 10. The attendee receives the tickets (with QR code) in their account and by email.
#### Responsibilities
- **Account management responsibilities (step 1)**
	- Authenticate the user during login
	- Manage user profiles
- **Conference catalog responsibilities (step 2-4)**
	- Maintain a searchable catalog of conferences
	- Display conference details and available ticket types
	- Filter conferences by relevant criteria
- **Shopping cart responsibilities (step 5-6)**
	- Add ticket selections to a basket
	- Manage basket contents (add, remove, update)
	- Calculate total cost including fees
- **Payment processing responsibilities (step 7-8)**
	- Securely collect and process payment information
	- Integrate with a payment gateway
	- Handle payment success and failure scenarios
- **Ticket generation responsibilities (step 9-10)**
	- Generate unique QR-coded tickets
	- Store tickets in the user account
	- Prevent ticket duplication and fraud
- **Notification responsibilities (step 9-10)**
	- Send confirmation emails after successful payment
	- Deliver tickets to the user account and email
	- Send error notifications for failed payments

### Core feature 2: booking a venue
- Responsible: Viktorija Panovska

> [!note] User story
> As an organizer, I want to be able to book a venue with certain specifications at a certain time to be able to host a conference.
#### Feature breakdown
 1. The organizer logs into an existing account and edits an existing conference. In the conference details, the organizer selects “Select Venue”.
 2. The organizer is presented with a list of available venues.
 3. The organizer filters and sorts the venues according to some specification (by capacity, price, available dates, location, available amenities…).
 4. The organizer selects a venue and is taken to a page with the full venue details: description, images, map of the venue, contact information for the owner. If the venue matches the organizer’s needs, the organizer presses “Book Venue”.
 5. In the booking menu, the organizer enters the dates of the conference, how many attendees they plan to host, which rooms from the venue map they would like to have access to, and any extra information they want to share with the venue owner. Once the user is ready, they press “Pay”.
 6. In the payment menu, the organizer enters their payment information (or they choose to autofill the information from a previous payment).
 7. The payment is processed.
 8. The organizer receives a confirmation of payment both on the platform and by email (or an error message if the payment failed).
 9. The venue owner receives a notification both on the platform and by email that somebody has booked their venue.
#### Responsibilities
- **Access control responsibilities (step 1)**
	- Authenticate the user
	- Authorize that the user can edit the selected conference.
- **Venue selection responsibilities (step 2-4)**
	- Load a list of available venues from a database of venues and present it to the user.
	- Allow filtering (by capacity, price, available dates, locations, amenities…) and sorting the list of venues.
	- Load the details of a selected venue from the database of venues and present them to the user.
- **Booking validation responsibilities (step 5)**
	- Ensure that the user can only select dates when the venue is available.
	- Validate that the venue is still available at the selected dates before proceeding to payment.
- **Draft management responsibilities (step 5)**
	- Autosave the booking details.
- **Saving payment details responsibilities (step 6)**
	- If the option is selected, save the entered payment details into a securely encrypted database.
	- Load the payment details associated with the user’s account from the database and give the user the option to autofill the payment form with them.
- **Payment processing responsibilities (step 7)**
	- Verify the correctness of entered payment details.
	- Securely encrypt payment details and send them to the payment processor (integrate an existing or implement a new payment gateway).
	- Attempt to connect with the bank and resolve the transaction, sending the funds on a success (integrate an existing or implement a new payment processor).
- **Notification responsibilities (step 8-9)**
	- Send a notification through the platform and by email to the organizer, notifying them that their payment has been successfully or unsuccessfully processed.
	- Send a notification through the platform and by email to the venue owner, notifying them that their venue has been booked, with information about the dates of the booking and details about the organizer and event.

### Core feature 3: creating the event schedule
- Responsible: Aitor Pascual

> [!note] User story
> As an organizer, I want to be able to create a schedule for events during the conference to arrange which rooms will be used.
#### Feature breakdown
 1. The organizer logs into an existing account and opens an existing conference that already has a booked venue.
 2. The organizer selects “Create Schedule”. The system shows a timetable grid with the conference days and the rooms booked from the venue.
 3. The organizer creates an event (talk, workshop, keynote, break…) and fills in the title, type, duration, speaker(s), expected number of attendees and required equipment (projector, microphones…).
 4. The organizer places the event into a room and time slot in the grid (e.g. by drag and drop).
 5. The system validates the placement: the room is free in that slot, the slot is within the booked dates and hours, the room capacity is enough, the speaker is not in two events at the same time, and the room has the required equipment.
 6. If there is a conflict, the system shows a warning explaining the conflict and suggests free rooms or time slots that would work.
 7. The organizer repeats steps 3–6 until all events are placed. The system saves the schedule as a draft automatically.
 8. The organizer previews the schedule and presses “Publish”.
 9. The system makes the schedule visible to attendees and notifies each speaker, on the platform and by email, of the room and time of their event.
 10. If the organizer later changes a published event, the system notifies the affected speakers and ticket holders about the change.
#### Responsibilities
- **Access control responsibilities (step 1)**
	- Authenticate the organizer
	- Authorize that the organizer can edit the selected conference
- **Timetable preparation responsibilities (step 2)**
	- Retrieve the booked rooms and their specifications from the venue booking
	- Generate the available time slots from the booked dates and hours
	- Present the timetable grid in the UI
- **Event management responsibilities (step 3-4)**
	- Validate the event details (required fields, duration, event type, speakers)
	- Store the event and its assigned room and time slot
- **Placement validation responsibilities (step 5-6)**
	- Check that the placement respects room availability, booked hours, room capacity and required equipment
	- Detect speakers assigned to overlapping events
	- Suggest free rooms and time slots that resolve the conflict
- **Draft management responsibilities (step 7)**
	- Autosave the draft schedule
- **Publishing responsibilities (step 8)**
	- Check that the schedule has no unresolved conflicts
	- Publish the schedule
	- Audit log who published the schedule and when
- **Notification responsibilities (step 9-10)**
	- Expose the published schedule to attendees
	- Notify each speaker of the room and time of their event on the platform and by email
	- Detect speakers and ticket holders affected by a change and notify them

### Core feature 4: reserving workshop seats
- Responsible: Irene Diego

> [!note] User story
> As an attendee, I want to be able to reserve a seat at a workshop at the conference I'm attending which have a limited number of available seats, so I can participate in that workshop.
#### Feature breakdown
 1. The attendee logs into their account on the platform.
 2. The attendee navigates through the schedules of all conferences they have bought tickets for.
 3. The system exhibits the chosen conference's workshops with each of their details (speaker, topic, duration, room number and seats).
 4. The attendee selects the workshop they want to join that has available seats and clicks “Reserve Seat”.
 5. The system validates if the attendee has a valid ticket for that conference.
 6. The system checks for any scheduling conflicts with the other workshops the client might have reserved.
 7. If it's valid and there are no conflicts, the system reserves the seats and that seat is no longer available.
 8. The attendee receives an email confirmation with the ticket details and a QR code.
 9. The schedule of the attendee updates in their personal account.
 10. The attendee can view or make any modification of the reservation.
#### Responsibilities
- **Access control and verification responsibilities (step 1, 5)**
	- Authentication of the attendee into the system.
	- Validation of the ticket of the attendee.
- **Schedule browsing responsibilities (step 2-3)**
	- View the workshop details, schedule, speaker information and capacity from the database.
	- Calculate and show the number of available seats in each of the workshops.
- **Validation of reservation responsibilities (step 4, 6)**
	- Check for any overlap with other events already booked by the attendee.
	- Guarantee that the capacity of the conference room has not been exceeded before finishing the reservation.
- **State management responsibilities (step 7, 9)**
	- The available seats decrease in the database.
	- Update of the attendee's reservation in their personal profile and schedule.
- **Cancellation responsibilities (step 10)**
	- Allow the cancellation of the reservation prior to a deadline.
	- Upon a cancellation update the available seats and the client schedule.
# Architecture — C4 Model
## C4 model

### L1 – System context
- Responsible: Viktorija Panovska

The Conference System is used by three types of users: attendees, who buy tickets, reserve workshop seats and view schedules; organizers, who create conferences, book venues and set the schedules; and speakers, who view the schedules of the conferences and events they speak at. The system relies on two external systems: a payment processor, to process ticket and venue payments, and an email server, to send confirmations and alerts.


![CON-C4-L1](c4-diagrams/CON-C4-L1.svg)
### L2 – Containers
- Responsible: Viktorija Panovska

The system is split into three containers:
- **User interface**: shows the user's profile and provides the interface for purchasing tickets, creating conferences and their schedules, and booking venues. It forwards the user's requests to the backend.
- **Backend**: processes the requests from the user interface, applies the business rules, queries the database and calls the payment processor and the email server.
- **Database**: stores accounts, conferences, venues and events.

**Why this architecture?**
We chose a classic three-tier architecture because it keeps presentation, business logic and data separated. 
The user interface can change without touching the business rules, all the rules and security checks are enforced in one place (the backend), and the browser never accesses the database directly. It is also simple to develop and deploy for a small team, and each container can be deployed and scaled on its own. 


![CON-C4-L2](c4-diagrams/CON-C4-L2.svg)
### L3 – Components
#### User interface
- Responsible: Irene Pascual
The user interface is split into six components, one for each main interaction of the users with the system:
- **Sign in & profile**: lets users log in and shows their tickets and reservations.
- **Conference catalog**: lists conferences and their ticket types.
- **Ticket basket**: holds the selected tickets and starts the purchase.
- **Venue booking**: lists venues and collects the booking details.
- **Schedule editor**: timetable grid where organizers place events.
- **Schedule viewer**: shows the schedule and lets attendees reserve workshop seats.

**Why independent components?** 
The components do not depend on each other; each one only communicates with the backend. We decoupled the user interactions on purpose: every component covers one interaction and gets all its data from the backend, so any shared state (the logged-in user, the tickets in the basket, the published schedule) lives in the backend and not in the user interface. 

This way a change or an error in one screen does not affect the others, and each component can be developed and tested separately. The drawback is that some data is requested from the backend more than once (for example, the conference details are loaded both in the catalog and in the schedule viewer).


![CON-C4-L3-UI](c4-diagrams/CON-C4-L3-UI.svg)
#### Backend
- Responsible: Aitor Pascual
The backend is split into six components:
- **Account component**: registers and authenticates users and stores their tickets and seat reservations.
- **Conference component**: manages conferences and venues, validates venue bookings and defines the ticket types.
- **Ticketing component**: manages the basket, checks out the purchase and generates the QR tickets.
- **Schedule component**: validates and publishes the event schedule and reserves workshop seats.
- **Payment component**: sends payments to the payment processor.
- **Notification component**: sends confirmation and alert emails.

**Why these components?**
- **Grouped by business area:** each of the first four components owns one business entity (accounts, conferences and venues, tickets, schedule), so the responsibilities that work on the same data stay together and each component can change without affecting the others.
- **Payment and notification as separate shared components:** several features need to pay or send emails (ticket purchase, venue booking, schedule publishing, seat reservation). Putting this in one component each avoids duplicating the logic, and they are the only components that talk to the external systems, so changing the payment provider or the email server only affects one component.
- **One-way dependencies:** the business components depend on the shared ones (Ticketing uses Conference for the ticket types and Account to store the tickets; Schedule uses Conference for the booked rooms and Account to store the reservations; all of them use Payment and Notification), and there are no circular dependencies.


![CON-C4-L3-Backend](c4-diagrams/CON-C4-L3-Backend.svg)
### Dynamic diagrams
#### Core feature 1: purchasing conference tickets
- Responsible: Mukhiddin Khalimetov
The attendee logs in through the user interface, which sends the credentials to the Account component. The attendee browses the conference catalog, adds tickets to the basket and confirms the purchase. The Ticketing component processes the payment through the Payment component, generates the QR tickets, stores them in the attendee's account and asks the Notification component to send them by email.


![CON-DynamicDiagram-CF1](c4-diagrams/CON-DynamicDiagram-CF1.svg)
#### Core feature 2: booking a venue
- Responsible: Viktorija Panovska
The organizer logs in through the user interface, which sends the credentials to the Account component. The Conference component validates that the organizer owns the conference and loads the available venues and their details from the database. Once the booking details are entered, the Payment component processes the payment through the payment processor and the Notification component emails the booking confirmation to the organizer and the booking alert to the venue owner.


![CON-DynamicDiagram-CF2](c4-diagrams/CON-DynamicDiagram-CF2.svg)
#### Core feature 3: creating the event schedule
- Responsible: Aitor Pascual
The organizer opens the schedule editor and places events in the timetable grid. The Schedule component gets the booked rooms and dates from the Conference component, checks conflicts and saves the draft events in the database. When the organizer publishes the schedule, the Schedule component saves it and asks the Notification component to email the speakers.


![CON-DynamicDiagram-CF3](c4-diagrams/CON-DynamicDiagram-CF3.svg)
#### Core feature 4: reserving workshop seats
- Responsible: Irene Diego
The attendee sends a seat reservation request through the user interface. The Schedule component checks the ticket and conflicts with the Account component, reserves the seat in the database and asks the Notification component to send the confirmation email.


![CON-DynamicDiagram-CF4](c4-diagrams/CON-DynamicDiagram-CF4.svg)
### Deployment diagrams

#### Development
- Responsible: Irene Diego
The system runs on each developer's laptop with Docker Desktop, in three containers: user interface, backend and database. The user interface runs as a development server with hot reload. Payments go to the payment processor in sandbox mode and emails go to a test email server.


![CON-Deployment-Development](c4-diagrams/CON-Deployment-Development.svg)
#### Production
- Responsible: Mukhiddin Khalimetov
The system runs on a production server (Ubuntu Server 24.04 with Docker Engine), in the same three containers. The web browser only communicates with the frontend container (Caddy), which serves the built web pages and forwards the user's requests to the backend. The backend reads from and writes to the PostgreSQL database and calls the real payment processor and email server.


![CON-Deployment-Production](c4-diagrams/CON-Deployment-Production.svg)
## Assignment of responsibilities to containers
- Responsible: Aitor Pascual

### User interface [container]

- **Sign in & profile**
	- Collect the login information and send it to the backend
	- Show the user's tickets and reservations
- **Conference catalog**
	- Display conference details and available ticket types
	- Filter conferences by relevant criteria
- **Ticket basket**
	- Add ticket selections to a basket
	- Manage basket contents (add, remove, update)
	- Calculate total cost including fees
- **Venue booking**
	- Allow filtering (by capacity, price, available dates, locations, amenities…) and sorting the list of venues
	- Ensure that the user can only select dates when the venue is available
	- Validate that the venue is still available at the selected dates before proceeding to payment
- **Schedule editor**
	- Present the timetable grid in the UI
	- Validate the event details (required fields, duration, event type, speakers)
	- Check that the placement respects room availability, booked hours, room capacity and required equipment
	- Detect speakers assigned to overlapping events
	- Suggest free rooms and time slots that resolve the conflict
- **Schedule viewer**
	- Check for any overlap with other events already booked by the attendee
	- Guarantee that the capacity of the conference room has not been exceeded before finishing the reservation

### Backend [container]

- **Account component**
	- Authenticate the user during login
	- Manage user profiles
	- Authorize that the user can edit a selected conference
	- Validation of the ticket of the attendee
- **Conference component**
	- Maintain a searchable catalog of conferences
	- Load a list of available venues from a database of venues
	- Load the details of a selected venue from the database of venues
	- Autosave venue booking details
- **Ticketing component**
	- Generate unique QR-coded tickets
	- Store tickets in the user account
	- Prevent ticket duplication and fraud
- **Schedule component**
	- Retrieve the booked rooms and their specifications from the venue booking
	- Generate the available time slots from the booked dates and hours
	- Store the event and its assigned room and time slot
	- Autosave the draft schedule
	- Check that the schedule has no unresolved conflicts
	- Publish the schedule
	- Audit log who published the schedule and when
	- View the workshop details, schedule, speaker information and capacity from the database
	- Calculate and show the number of available seats in each of the workshops
	- Decrease the available seats in the database
	- Update the attendee's reservation in their personal profile and schedule
	- Allow the cancellation of the reservation prior to a deadline
	- Upon a cancellation, update the available seats and the attendee's schedule
- **Payment component**
	- Securely collect and process payment information
	- Verify the correctness of entered payment details
	- Securely encrypt payment details and send them to the payment processor
	- Integrate with a payment gateway
	- Handle payment success and failure scenarios
	- If the option is selected, save the entered payment details into a securely encrypted database
	- Load the payment details associated with the user's account and give the user the option to autofill the payment form with them
- **Notification component**
	- Send confirmation emails after successful payment
	- Send error notifications for failed payments
	- Deliver tickets to the user account and email
	- Notify the organizer through the platform and by email whether their payment has been processed
	- Notify the venue owner through the platform and by email that their venue has been booked
	- Expose the published schedule to attendees
	- Notify each speaker of the room and time of their event on the platform and by email
	- Detect speakers and ticket holders affected by a change and notify them

### Database [container]

- Store accounts, tickets and seat reservations
- Store conferences, venues and ticket types
- Store events and schedules


## Assignment of responsibilities to components
- Responsible: Viktorija Panovska

![CON-Responsibilities](c4-diagrams/CON-Responsibilities.svg)