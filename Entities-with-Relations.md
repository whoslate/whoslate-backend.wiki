# Entities

### User
* user_id (primary key)
* phone_number
* phone_country_code
* password
* full_name
(phone_number and phone_country_code) would be unique

### Event
* event_id (primary key)
* event_name
* organizer_user_id (foreign key)
* event_desc
* start_time
* key_for_attendee

### Attendance
* attendance_id (primary key)
* time
* event_id (foreign key)
* user_id (foreign key)

# Relations of Entities
* ```User``` create\delete\update ```Event```
* ```User``` attend ```Event``` by creating ```Attendance```
