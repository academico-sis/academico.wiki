# Overview
When a student is enrolled in a course, a `enrollment` model is created.

[[/images/enrollment.png|Enrollment model relations]]

# Enrollment lifecycle
 Enrollment can happen through `courses.available` view or the course show and attendance views. The `storeEnrollment` route (`EnrollmentController@store`) is called to create the enrollment. Validation ensures we have a student_id and a course_id, and we retrieve this course from the DB before proceeding.

We then check if the user is allowed to perform the operation (gate `enroll-in-course`). We finally call `enroll()` on the `student` class to create the enrollment if the selected course (and in children courses, if any) and to update the client lead status ID to "active".

By default, the enrollment receives the status of "pending", meaning it is active but not yet paid.

If the course has children, an enrollment is automatically created for the children courses as well, with the parent enrollment ID referenced in the `parent_id` field of the database.

# Billing
When a client pays for a course, a `PreInvoice` is generated, along with `PreInvoiceDetails` (products). The status of the enrollment is updated. The method to call is `markAsPaid()` on the `Enrollment` class. This will automatically update the status of children enrollments, if any.

The method is called in EnrollmentCheckoutController@create() along with a parameter to trigger (or not) invoice data transmission to an external accounting system.

# Updating an enrollment
## Changing courses

## Changing status
It is not possible to change the status of an enrollment from _paid_ to _pending_.

# Deleting an enrollment
When an enrollment is deleted, we use Laravel's soft delete feature to remove it from all queries while keeping it in the database. The only place where the deleted enrollments are visible is in the Enrollment CRUD when ew enable the _withTrashed_ filter