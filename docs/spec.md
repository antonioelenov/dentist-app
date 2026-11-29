# Dentist App — Specification

## v1

### User stories

- As a patient, I can view all the services without an account, select one or more, and book them (booking requires an account).
- As a patient, I must register an account on the website to book appointments, and verify it with a code sent to my email.
- As a patient, I get approved / denied messages by email, and I can see the status of my appointment on the website.
- As a patient, I can see my appointments and their status (realized / waiting for approval / approved / denied / canceled / missed).
- As a patient, I can cancel an appointment up to 24 hours before its date.
- As an admin, I can add / remove services (they rarely change).
- As an admin, I can approve / deny appointments and see the patients' history of previous realized appointments.
- As an admin, I update the patient's history right after the appointment is done, when the patient pays.

### Rules

**General**
- Receptionists and doctors all have admin rights.
- Payment is only done locally, never before the service is realized.
- The website is in Macedonian; phone numbers must start with +389 to register.
- Working hours: Mon–Fri, 09:00–19:00.
- One doctor is available (he is also the owner).
- Patients must identify with an ID card when they come to their appointment.

**Services**
- Removing a service doesn't delete it — it's disabled and stays in the background, so patients' history can still show it.

**Booking**
- An unapproved appointment doesn't hold the slot, so multiple patients can request it. The admin chooses who gets it (usually the first who requested). All the others get an email that the slot is taken and should pick another one.
- An appointment lasts from its start time + the sum of the durations of the selected services. Patients can't book if it would end after closing time.
- Patients can't see which services other patients selected — only their own.

**Appointment status**
- An appointment moves between states: waiting for approval / approved / denied → realized, missed or canceled.
- The patient's history shows all realized appointments.
- An appointment is automatically marked **missed** one hour after its end time, if it wasn't marked realized.
- A **waiting** appointment is automatically marked **denied** if its start time passes and nobody approved or denied it.

### Initial services

| Service | Duration | Price (MKD) |
|---|---|---|
| Checkup / consultation | 20 min | 200 |
| Cleaning (removing tartar) | 30 min | 1000 |
| Filling | 45 min | 1500 |
| Root canal treatment | 90 min | 3000 |
| Tooth extraction | 30 min | 700 |
| Wisdom tooth extraction | 60 min | 3000 |
| Teeth whitening | 60 min | 8000 |
| Crown | 60 min | 9000 |
| Bridge | 90 min | 25000 |
| Dental implant | 120 min | 15000 |
| Children's checkup | 20 min | 500 |
| Fluoride treatment | 15 min | 300 |

## v2

### User stories

- As a patient, I get approved / denied messages by SMS, on the phone number I registered with.
- As a patient, I verify my account with a code sent by SMS.
- As an admin, I can ban a user / account.

### Rules

- Some services are automatically blocked for a certain amount of time if a service that blocks them was realized before.
- Accounts that reach 5 missed appointments get banned.
- Banned users can't create a new account with the phone number / email they registered with.
