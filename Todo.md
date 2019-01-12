# NOW

EVALUATION MODULE
 - Add skills <-> course association screen
 - Add skills evaluation screen
 - Add course result screen

[get help] Results Monitoring : filter by period

Review permissions in views + methods. Call permissions from controllers everywhere. Edit method available even when the button is hidden -> not good.

Re-enable and finish FK constraints. Review original data so that all migrations pass.

Security : VALIDATE INPUTS ! 

- check that all types of comments are displayed somewhere
- remove quantities in cart. If an item is added twice, add it twice (is it possible ?)
- grades edit screen needs refactor. Allow to add grade types.
- translate models names (CRUD)


Endpoint testing
 - create a course
 - edit classes schedule: add and remove events.
 - enrollment and invoicing process


# THEN




- HR management
- calendars
- reports (watch Laracasts first). Check laracharts package.

- attendance: emails to teachers and parents




# THEN

Enable bug tracker
Exceptions management.
Feature Comparison with current version. Make sure that nothing will be missing.
Add queue system / cache / etc. (optimizing)
Improve comments modals on student details view (do not reload the whole page)

Autocomplete for name, price, hours fields... when creating a new course
Edit or add phone numbers for students and additional contacts


=== clean data

* remove SIN NIVEL from levels (set null) and names
* Also remove - from names when nothing follows
* ensure that unicity constraints are respected.


=== LATER
- institutions
- professions
- external courses creation
- resources planification assistant
- add books to course
- discounts management
- clients / leads management


=== thoughts / maybe / later

Is enrollment status necessary? We could simply check if an invoice exists...
Also, it will be necessary to add a table enrollment_preinvoice so that one preinvoice can refer to several different enrollments.

History of an enrollment -> log actions to display on the enrollment details page.
Idem for a student ?

Self enrollment by students for the next cycle.

Courses schedule display in courses list could be better.

Usefulness of the general peda comments ? Switch to a tag system instead

Option to create child courses directly when creating a new course.