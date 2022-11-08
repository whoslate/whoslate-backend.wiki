# Entities

### User
* userId (unique)
* phoneNumber (unique)
* email (unique)
* fullName

### Course
* courseId (unique)
* courseName
* admin (foreign key to User)
* courseDesc

### Class
* classId (unique)
* courseId (foreign key)
* startTime
* keyForAttendent

### Attendance
* attendanceId (unique)
* classId (foreign key)
* userId (foreign key)