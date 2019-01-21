# Course-related models
## `Campus`
This model is not yet fully used. We need it to make the difference between internal courses (ID=1) and external courses (ID=2).

## `Course` and `CourseTime`
The course core information is defined through its relations with other models: a course belongs to a `campus`, a `level`, a teacher (`User`), a `room`, a `rhythm` and a `period`.

A course also has relations to `CourseTime` an `Event` models. A `CourseTime` defines the day and hours of every class, which repeat through the course date span. `Event` models represent each class session.

A course has many `Enrollment` models.

A course may have a parent `Course`: this is used when a single course has several modules within the same period. For instance a course that covers levels 1 and 2 may be divided into two child courses (one for each level). In this case, we create models for each child courses (DB field `parent_course_id`), as well as a model for the parent course. Creating an enrollment in the parent course automatically creates enrollments in child courses.

Finally, a course may have EvaluationType models attached to it (grades-based evaluation, skills-based evaluation, etc).

## `Event`
An `Event` represents a session of class. It has precise start/end dates. It belongs to a `Course` and to a `CourseTime`. When a `CourseTime` model is modified, we need to update all related `Event` models

# Evaluation-related models
## `EvaluationType`
## `Grade`
A `Grade` model represents an individual grade obtained by a student. It belongs to a course and to a `GradeType`

## `GradeType`
For instance: oral interaction, grammar, final exam, etc. A `GradeType` will be attached to a course. In this case, it will appear in the grades list, for the teacher to enter the grade of each student.

# Course management models
## `Attendance`
An `Attendance` model links a `User` and an `Event`. For every class, the teacher will create an `Attendance` record for each student enrolled in the course.

An `Attendance` model belongsTo an `AttendanceType` model (present, absent, late, etc). When an Attendance model is created with a specific `AttendanceType`, we will need to send an email to the student and/or their parents. Through model events, we watch for such a record, and trigger the appropriate actions when it is created.

## `Comment`
We use a unique table to store all types of comments. Polymorphic relations allow us to link each `Comment` model to another model - mainly `Enrollment`, `Grade`, `Result`, `PreInvoice`.

# Enrollments-related models
## `Enrollment`
An enrollment links a student to a course. By default, it is created with the `EnrollmentStatusType` "pending" (id=1) and later modified when the course is paid by the user.

## `Cart`
A `Cart` model is created when a user purchases a new course. The enrollment is created with a 'pending' status. When the user pays the enrollment, we add the enrollment to their "cart", very much like a shopping cart in an e-commerce application. A `Cart` model represents a product. If the user purchases two courses, we create two `Cart` models.
To complete the order, we change the enrollments' status to `paid` and we clear the user cart.

A `Cart` is defined through a polymorphic relation with different other models: `Enrollment`, `Book`, `Fee`...

## `Fee`
A fee will be, for instance, an administrative fee that will be charged to the users in addition to an enrollment.

