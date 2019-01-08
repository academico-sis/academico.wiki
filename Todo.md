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


=== Questions for code audit

(intro text).
- young project. Explain what it does.
- non-pro dev. Laravel. VueJS. Everything work and this is not my first project. But there are probably mistakes I make, or weaknesses in the code I write.
- i need advice to improve my skills, and to improve the quality of this project.

Github link.

The code has been largely documented to help you understand what happens from the user perspective, even if you have not used the app yet: README file, comments preceding classes and methods.

+ include DB schemas by "modules" : USERS, COURSES, HR, ENROLLMENTS. Maybe add comments beneath each table to explain what it does? Or hand-draw a mindmap with relationships between models :)

Here are the points I am primarily interested in getting feedback on:

- DATABASE STRUCTURE: are there any weaknesses in the structure of the database? Any recommendations to ensure integrity of the data?

- CODE SECURITY: while not a sensible app, user data is manipulated and invoices are generated through the app. Mistakes can not be tolerated here. I need an assessment of how robust the enrollment and invoicing processes are. Also, I'd like to know how I can make the app more robust in general (reduce the probability for errors or bugs to occur, and/or better track them).

- MAINTAINIBILITY: I don't want to turn the app into a large-scale system. I don't need to decouple the code from the framework. I chose Laravel with the idea of sticking to this framework in particular, so I don't mind using Eloquent within my models, and not using interfaces for instance. However, I need the code to be robust and easy to maintain. I need an assessment of how easy it is to contribute to the project (e.g. understand the code, and build a new module, or debug something in the future if a bug is discovered). Does the project enforce best practices with Laravel and PHP development in general? What could be done to improve the clarity and reliability of the code?

- ACCURACY. The app generates reports, mainly based on the enrollments data. While everything has been working in my experience, I ned to ensure that the data generated in the reports will work as intented in any given situation allowed by the app. A close look at the tests written for this module is very important.

- GENERAL SUGGESTIONS. You will likely have suggestions to improve the technical aspects of this application. I have many features in mind for further developpment ; but I'm interested in getting an assessment of the quality of the code written so far. If there are some parts that need to be restructured, I'd like to do it before letting the application grow any further (which will make any structural changes more difficult).


Selection criteria

 - show me the projects you have worked on. Explain how you work: what is important for you when you code, how do you keep your code well structured, etc. What is your experience with Laravel? With VueJS?

 - estimate of how you will use the time allowed by the budget.

 - 
