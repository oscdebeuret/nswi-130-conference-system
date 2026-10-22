# ConferenceManagement System

## Core features and responsibilities


### Purchasing conference tickets

#### Feature breakdown

 1. The attendant logs into their account on the platform.
 2. The attendant is presented with a catalog of conferences they can search through.
 3. The attendant selects a conference and is shown the conference details.
 4. The attendant selects a ticket type (e.g. standard, VIP, 1 day, 3 day...)
 5. The ticket is put in the user's shopping basket.
 6. The attendant selects "purchase everything in the basket".
 7. The attendant enters payment information (or they choose to autofill the information from a previous payment).
 8. The payment is processed
 9. The attendant receives a confirmation of payment both on the platform and by email (or an error message if the payment failed).
 10. The attendant receives the tickets (with QR code) in their account and by email.

#### Responsibilities

##### Account management responsibilities (step 1)
- Authenticate the user during login
- Manage user profiles

##### Conference catalog responsibilities (step 2-4)
- Maintain a searchable catalog of conferences
- Display conference details and available ticket types
- Filter conferences by relevant criteria

##### Shopping cart responsibilities (step 5-6)
- Add ticket selections to a basket
- Manage basket contents (add, remove, update)
- Calculate total cost including fees

##### Payment processing responsibilities (step 7-8)
- Securely collect and process payment information
- Integrate with a payment gateway
- Handle payment success and failure scenarios

##### Ticket generation responsibilities (step 9-10)
- Generate unique QR-coded tickets
- Store tickets in the user account
- Prevent ticket duplication and fraud

##### Notification responsibilities (step 9-10)
- Send confirmation emails after successful payment
- Deliver tickets to the user account and email
- Send error notifications for failed payments



### Booking a venue

As an organizer, I want to be able to book a venue with certain specifications at a certain time to be able to host a conference.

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
##### Access control responsibilities (step 1)
- Authenticate the user
- Authorize that the user can edit the selected conference.

##### Venue selection responsibilities (step 2-4)
- Load a list of available venues from a database of venues and present it to the user.
- Allow filtering (by capacity, price, available dates, locations, amenities…) and sorting the list of venues.
- Load the details of a selected venue from the database of venues and present them to the user.  

##### Booking validation responsibilities (step 5)
- Ensure that the user can only select dates when the venue is available.
- Validate that the venue is still available at the selected dates before proceeding to payment.

##### Draft management responsibilities (step 5)
- Autosave the booking details.

##### Saving payment details responsibilities (step 6)
- If the option is selected, save the entered payment details into a securely encrypted database.
- Load the payment details associated with the user’s account from the database and give the user the option to autofill the payment form with them.

##### Payment processing responsibilities (Step 7)
- Verify the correctness of entered payment details.
- Securely encrypt payment details and send them to the payment processor (integrate an existing or implement a new payment gateway).
- Attempt to connect with the bank and resolve the transaction, sending the funds on a success (integrate an existing or implement a new payment processor).  

##### Notification responsibilities (step 8-9)
- Send a notification through the platform and by email to the organizer, notifying them that their payment has been successfully or unsuccessfully processed.
- Send a notification through the platform and by email to the venue owner, notifying them that their venue has been booked, with information about the dates of the booking and details about the organizer and event.



### Creating the event schedule

As an organizer, I want to be able to create a schedule for events during the conference to arrange which rooms will be used.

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

##### Access control responsibilities (step 1)
- Authenticate the organizer
- Authorize that the organizer can edit the selected conference

##### Timetable preparation responsibilities (step 2)
- Retrieve the booked rooms and their specifications from the venue booking
- Generate the available time slots from the booked dates and hours
- Present the timetable grid in the UI

##### Event management responsibilities (steps 3–4)
- Validate the event details (required fields, duration, event type, speakers)
- Store the event and its assigned room and time slot

##### Placement validation responsibilities (steps 5–6)
- Check that the placement respects room availability, booked hours, room capacity and required equipment
- Detect speakers assigned to overlapping events
- Suggest free rooms and time slots that resolve the conflict

##### Draft management responsibilities (step 7)
- Autosave the draft schedule

##### Publishing responsibilities (step 8)
- Check that the schedule has no unresolved conflicts
- Publish the schedule
- Audit log who published the schedule and when

##### Notification responsibilities (steps 9–10)
- Expose the published schedule to attendees
- Notify each speaker of the room and time of their event on the platform and by email
- Detect speakers and ticket holders affected by a change and notify them



### Reserving workshop seats

As an attendee, I want to be able to reserve a seat at a workshop at the conference I'm attending which have a limited number of available seats, so I can participate in that workshop.

#### Feature breakdown
1. The attendant logs into their account on the platform.
2. The attendant navigates another the schedules of all conferences they have bought tickets for.
3. The system exhibits the chosen conference's workshops with each of their details (speaker, topic, duration, room number and seats).
4. The attendant selects the workshop they want to join that has available seats and clicks “Reserve Seat”.
5. The system validates if the attendant has a valid ticket for that conference.
6. The system checks for any scheduling conflicts with the other workshops the client might have reserved.
7. If it's valid and there are no conflicts, the system reserves the seats and that seat is no longer available.
8. The attendant receives an email confirmation with the ticket details and a QR code.
9. The schedule of the attendant updates in their personal account.
10. The attendant can view or make any modification of the reservation.

#### Responsibilities

##### Access control and verification responsibilities (steps 1,5)
- Authentication of the attendant into the system.
- Validation of the ticket of the attendant.

##### Schedule browsing responsibilities (step 2,3)
- View the workshop details, schedule, speaker information and capacity from the database.
- Calculate and show the number of available seats in each of the workshops.

##### Validation of reservation responsibilities (step 4,6)
- Check for any overlap with other events already booked by the attendant.
- Guarantee that the capacity of the conference room has not been exceeded before finishing the reservation.

##### State management responsibilities (step 7, 9)
- The available seats decrease in the database.
- Update of the attendants reservation in their personal profile and schedule.

##### Cancellation responsibilities (step 10)
- Allow the cancellation of the reservation prior to a deadline.
- Upon a cancellation upgrade the available seats and the client schedule.