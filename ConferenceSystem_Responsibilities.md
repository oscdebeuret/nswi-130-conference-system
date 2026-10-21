# Conference System

## Core features and responsibilities

### Feature: Purchase tickets

As an attendant, I want to be able to purchase tickets for the conference so that I can sign up to attend the conference.

#### Feature breakdown

1. The user creates an account on the platform.
2. Search through a catalogue of conferences.
3. Select a conference.
4. Select ticket type.
5. The ticket is put in a basket.
6. Select purchase everything in the basket.
7. Enter payment information (or autofill from past payment).
8. Process payment.
9. Receive confirmation email (or error email that the payment did not process).
10. Receive tickets (with QR code) in account and on email.

#### Responsibilities

##### Account management responsibilities
- Register new user accounts
- Authenticate users during login
- Manage user profiles and stored payment methods

##### Conference catalog responsibilities
- Maintain a searchable catalog of conferences
- Display conference details and available ticket types
- Filter conferences by relevant criteria

##### Shopping cart responsibilities
- Add ticket selections to a basket
- Manage basket contents (add, remove, update)
- Calculate total cost including fees

##### Payment processing responsibilities
- Securely collect and process payment information
- Integrate with a payment gateway
- Handle payment success and failure scenarios

##### Ticket generation responsibilities
- Generate unique QR-coded tickets
- Store tickets in the user account
- Prevent ticket duplication and fraud

##### Notification responsibilities
- Send confirmation emails after successful payment
- Deliver tickets to the user account and email
- Send error notifications for failed payments

### Feature: Book a venue

As an organizer, I want to be able to book a venue with certain specifications at a certain time for the conference to be able to organize a conference.

#### Feature breakdown

1. The user creates an account on the platform or logs into an existing account.
2. The user creates a new conference or selects and edits an existing conference. In the conference details, the user selects "Arrange Venue".
3. The user is presented with a list of available venues with their specifications, taken from a database of venues.
4. The user filters the venues by capacity, price, available dates, locations, certain amenities (parking, smoking areas, etc.).
5. The user selects a venue and is taken to a page with the full venue details: description, images, map of the venue, contact information for the owner. If the venue matches the user's needs, the user presses "Book Venue".
6. In the booking menu, the user enters the dates of the conference, how many attendants they plan to host, which rooms from the venue map they would like to have, and any extra information they want to share with the venue owner. Once the user is ready, they press "Pay".
7. In the payment menu, the user enters their payment information (or autofill the information from the previous payment).
8. The payment is processed.
9. The user receives a confirmation of payment both on the platform and by email (or an error message if the payment failed).
10. The venue owner receives a notification both on the platform and by email that somebody has booked their venue.

#### Responsibilities

##### Venue catalog responsibilities
- Maintain a database of venues with specifications (capacity, price, dates, location, amenities)
- Provide venue search and filtering capabilities
- Display venue details including images, maps, and contact information

##### Conference management responsibilities
- Enable creation and editing of conference details
- Link conferences to booked venues
- Store conference configuration and associated data

##### Booking management responsibilities
- Handle venue selection and booking requests
- Manage booking parameters (dates, capacity, room selection, extra information)
- Track booking status and history

##### Payment processing responsibilities
- Securely collect and process payment for venue booking
- Integrate with a payment gateway
- Handle payment success and failure scenarios

##### Notification responsibilities
- Send booking confirmation to the organizer (platform and email)
- Notify the venue owner about a new booking (platform and email)
- Send error messages for failed payments

### Feature: Reserve workshop seat

As an attendant, I want to be able to reserve a seat at workshops with limited seats, so I can attend.

#### Feature breakdown

1. The attendant browses the list of workshops available at the conference.
2. The attendant selects a workshop of interest.
3. The system displays workshop details including capacity, remaining seats, schedule, and prerequisites.
4. The attendant requests a seat reservation.
5. The system checks if seats are available.
6. The system reserves a seat and confirms the reservation.
7. The attendant receives a confirmation of the reservation (in account and by email).
8. The system updates the remaining seat count.
9. If the workshop reaches capacity, additional requests are placed on a waitlist.
10. If a seat becomes available (someone cancels), the next person on the waitlist is offered the seat.

#### Responsibilities

##### Workshop catalog responsibilities
- Maintain a list of workshops with details (capacity, schedule, prerequisites)
- Display real-time seat availability
- Enable search and filtering of workshops

##### Reservation management responsibilities
- Process seat reservation requests
- Check seat availability before confirming
- Reserve seats and update capacity counts
- Handle reservation cancellations

##### Waitlist management responsibilities
- Place attendants on a waitlist when capacity is reached
- Automatically offer seats from the waitlist when they become available
- Notify waitlisted attendants about seat availability

##### Notification responsibilities
- Send reservation confirmations (platform and email)
- Notify attendants about waitlist status changes
- Send reminders about upcoming workshops

### Feature: Create schedule

As an organizer, I want to be able to create a schedule for events during the conference to arrange which rooms will be used.

#### Feature breakdown

1. The organizer selects the conference to schedule.
2. The organizer views available rooms (from the booked venue).
3. The organizer creates time slots for events (talks, workshops, breaks).
4. The organizer assigns speakers and topics to time slots.
5. The organizer assigns rooms to time slots.
6. The system checks for scheduling conflicts (room double-booking, speaker overlaps).
7. The organizer reviews and finalizes the schedule.
8. The schedule is published to attendants.
9. Attendants can view the schedule in their account or on the mobile app.

#### Responsibilities

##### Room management responsibilities
- Import rooms from the booked venue
- Display room specifications (capacity, equipment, location)
- Track room availability across time slots

##### Schedule creation responsibilities
- Enable creation of time slots for conference events
- Assign topics, speakers, and rooms to time slots
- Support different event types (talks, workshops, breaks)

##### Conflict detection responsibilities
- Detect room double-booking conflicts
- Detect speaker scheduling overlaps
- Alert the organizer about scheduling conflicts before finalization

##### Schedule publication responsibilities
- Publish the finalized schedule to attendants
- Support real-time schedule updates if changes occur
- Provide version history of schedule changes

##### Schedule viewing responsibilities
- Display schedule in a user-friendly format (timeline or calendar view)
- Allow filtering by room, speaker, or event type
- Provide offline access to the schedule during the conference