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
* time
* classId (foreign key)
* userId (foreign key)

# Relations of Entities

* ```User``` can create a ```Course```. 
* ```Course``` can create many ```Class```.
* ```User``` take ```Attendance``` to ```Class```. 