+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
======================== NOW ======================================
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

Feature tests to write from the UI
 - create a course
 - edit classes schedule: add and remove events.

EVALUATION MODULE
 - MEDIUM - Add skills <-> course association screen
 - MEDIUM - Add skills evaluation screen
 - EASY - Add course result screen

Make student details editable from student details + associated contact data.

Attach comments to a student : peda + adm.

Show enrollment -> bug. but works from pendings view.

Make course result editable + polish UI + monitor results per period / course / etc.

Print or export the student roaster.

Display a monitoring view of last adm comments

Tunnel d'inscription dans un cours

Tunnel de création d'utilisateur.

- attendance:
    - view from the course list.
    - monitor

migrations : check that unicity constraints are respected.

Review permissions in views + methods. Call permissions from controllers everywhere. Edit method available even when the button is hidden -> not good.

Re-enable and finish FK constraints. Review original data so that all migrations pass.

Security : VALIDATE INPUTS ! Check all routes + protect them.

course creation
 - add course override store method with child courses creation process (loop).
 - autocomplete for name, price, hours fields...
 - add capability to delete the room, teacher or evaluation associated to course

Course details -> use Backpack views ? StudentsCRUD with a scope to select only members of the course? Or create another RoasterCrudController ?

- accentuated caracters are not rendered by the default font (change it?)
- add period selection in enrollment screen
- on student details, show course info (room, etc) when hovering?
- on student details, show the type of relationship the other contacts represent to the student
- tables responsive everywhere
- differenciate adm comments and peda comments. Usefulness of the general peda comments ?
- check that all types of comments are displayed somewhere
- remove quantities. If an item is added twice, add it twice (is it possible ?)
- some statuses stored in the DB are not translated... -> translate all models
- grades edit screen needs refactor. Allow to add grade types.
- Allow to add phone numbers upon register.



+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
======================== THEN ======================================
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-

- HR management
- calendars
- reports (watch Laracasts first). Check laracharts package.

+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
======================== THEN / BETA ===============================
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-
Enable bug tracker
Exceptions management.
Feature Comparison with current version. Make sure that nothing will be missing.
Add queue system / cache / etc. (optimizing)

=== clean data

remove SIN NIVEL from levels (set null) and names
Also remove - from names when nothing follows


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
