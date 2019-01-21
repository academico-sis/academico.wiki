# Courses
## Campus
This model is not yet fully used. We need it to make the difference between internal courses (ID=1) and external courses (ID=2).


# Course management
## Attendance
An `Attendance` model links a `User` and an `Event`. For every class, the teacher will create an `Attendance` record for each student enrolled in the course.

An `Attendance` model belongsTo an `AttendanceType` model (present, absent, late, etc). When an Attendance model is created with a specific `AttendanceType`, we will need to send an email to the student and/or their parents. Through model events, we watch for such a record, and trigger the appropriate actions when it is created.

# Enrollments
## Cart
