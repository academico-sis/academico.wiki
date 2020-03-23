# Overview
When a student is enrolled in a course, a `enrollment` model is created.

[[/images/enrollment.png|Enrollment model relations]]

# Enrollment lifecycle
 Enrollment can happen through `courses.available` view or the course show and attendance views. The `storeEnrollment` route (`EnrollmentController@store`) is called to create the enrollment. Validation ensures we have a student_id and a course_id, and we retrieve this course from the DB before proceeding.

We then check if the user is allowed to perform the operation (gate `enroll-in-course`). We finally call enroll() on the student model to create the enrollment if the selected course (and in children courses, if any) and to update the client lead status ID to "active".

By default, the enrollment receives the status of "pending", meaning it is active but not yet paid.

# Billing

# Updating an enrollment
## Changing courses
## Changing status

# Deleting an enrollment
