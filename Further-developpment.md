
## Then
* reports. Count internal and add manual external + exams (import afc2 tables)
* Spanish translation
* Logs
* Enable bug tracker
* Moodle login
* Translate all emails
* Improve enrollment / available courses list (filters) + write tests
* migrate Gitlab issues
* v1

## Then

* mailerlite sync
* manage leaves (show on calendar, update events, etc)
* show "orphan" events in calendar / dashboard

=== LATER
- institutions / professions (import afc2 tables)
- external courses creation
- resources planification assistant
- add books to course
- discounts management -> import afc2 tables (beneficiario)
- clients / leads management -> import afc2 lead_types table
- partial payments / installments -> import afc2 table !

- scheduled tasks monitoring (last execution date)


=== thoughts / maybe / later

* Is enrollment status necessary? We could simply check if an invoice exists...

* History of an enrollment -> log actions to display on the enrollment details page. Idem for a student ?

* Self enrollment by students for the next cycle.

* Courses schedule display in courses list could be better.

* Usefulness of the general peda comments ? Switch to a tag system instead

* Option to create child courses directly when creating a new course.

* Is it useful to store the cart in the DB? Why not in the session?

* How to deal with installments / partial payments?

* Test Odoo link