# Course-related models
## Campus
This model is not yet fully used. We need it to make the difference between internal courses (ID=1) and external courses (ID=2).

## Course
The course core information is defined through its relations with other models: a course belongs to a `campus`, a `level`, a teacher (`User`), a `room`, a `rhythm` and a `period`.


# Course management models
## Attendance
An `Attendance` model links a `User` and an `Event`. For every class, the teacher will create an `Attendance` record for each student enrolled in the course.

An `Attendance` model belongsTo an `AttendanceType` model (present, absent, late, etc). When an Attendance model is created with a specific `AttendanceType`, we will need to send an email to the student and/or their parents. Through model events, we watch for such a record, and trigger the appropriate actions when it is created.

## Comment
We use a unique table to store all types of comments. Polymorphic relations allow us to link each `Comment` model to another model - mainly `Enrollment`, `Grade`, `Result`, `PreInvoice`.

# Enrollments-related models
## Cart
A `Cart` model is created when a user purchases a new course. The enrollment is created with a 'pending' status. When the user pays the enrollment, we add the enrollment to their "cart", very much like a shopping cart in an e-commerce application. A `Cart` model represents a product. If the user purchases two courses, we create two `Cart` models.
To complete the order, we change the enrollments' status to `paid` and we clear the user cart.

A `Cart` is defined through a polymorphic relation with different other models: `Enrollment`, `Book`, `Fee`...

