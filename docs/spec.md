v1:
Stories:
-As a patient I can view all the services without an account, select only one or more and book them with an account only.
-As a patient I must register with an account on the website to be able to book appointments, get a verification code via email to verify the account.
-As a patient I get approved / denied appointments messages via email, on email I registered with and can see the status of the application on the website.
-As a patient I can see my appointments and their status (realized / waiting for approval / approved / denied / canceled / missed)
-As a patient I can cancel an appointment 24 hours before the booked appointment's date.
-As an admin I can add / remove services, although the services rarely change.
-As an admin I can approve / deny appointments, and have logs of the patients' previous realized appointments.
-As an admin I have to update the patients' logs right after he is done with the appointment, the moment the patient is paying.

Rules:
-Receptionists and doctors all have admin,
-Payment is only done locally, no payment before the service is realized.
-The website is in Macedonian, phone number must start with +389 to register.
-Working hours: Mon-Fri 09:00-19:00.
-One doctor available, he is also the owner.

-Removing service doesn't mean completely deleting in, it's temporarily disabled and the service stays in the background, so patients' logs can still show them.

-Unapproved appointment doesnt hold the slot, so multiple patients can try to book it, the admin chooses who gets the slot (commonly the first who tried to book it), all the other patients who tried to book it will get an email that the slot is booked and to select another slot.
-An appointment slot lasts from the appointment's start time + duration of the sum of selected services, patients cannot book an appointment for services that will exceed the closing time.
-The patient's logs stores all the realized appointments, the unrealized appointments store themselves in an active appointments section (waiting for approval / approved / denied), and store it self to realized if realized, store it to missed section if missed, store it to canceled if canceled.
-Patients can't see what service is selected on appointments made by other patients, only theirs.
-Patients must identify with ID when they come to their appointment.
-Appointment is marked missed automaticly after an hour passes from the appointment's end time.
-Waiting appointments mark themselves denied after the appointment's start time passes yet nobody has approved / denied it.

-Initial services:
Service - duration - price (MKD)
Checkup / consultation -  20 min - 200
Cleaning (removing tartar) -  30 min - 1000
Filling - 45 min - 1500
Root canal treatment - 90 min - 3000
Tooth extraction - 30 min - 700
Wisdom tooth extraction - 60 min - 3000
Teeth whitening - 60 min - 8000
Crown - 60 min - 9000
Bridge - 90 min - 25000
Dental implant - 120 min - 15000
Children's checkup - 20 min - 500
Fluoride treatment - 15 min - 300

v2:
Stories:
-As a patient I get approved/denied appointments messages via SMS, on the phone number that I registered with.
-As a patient I must register with an account on the website to be able to book appointments, get a verification code via SMS to verify the account.
-As an admin I can ban a user / account.

Rules:
-Some services are automaticly blocked by booking a certain amount of time, if a service that blocks it was realized before.
-Profiles that get to 5 missed appointments get banned.
-Banned users cannot make another profile with the phone number / email that they used to register.
