# Database design

Units: prices in MKD (whole numbers), durations in minutes.

## Tables

### account
- id
- first_name
- last_name
- phone_number
- email
- password_hash
- role (admin / patient)
- verified (true / false)
- verification_code
- code_expires_at

### service
- id
- name
- price
- duration
- enabled (true / false)

### appointment
- id
- date_time
- status (waiting / approved / denied / canceled / missed / realized)
- account_id → account.id

### appointment_service
- id
- appointment_id → appointment.id
- service_id → service.id
- price_at_booking
- duration_at_booking

## Relations

- account 1:N appointment (via `appointment.account_id`)
- appointment M:N service (via `appointment_service`)
