## Before audit
* tests...
* clean and reorganize models and controllers
* hightlight methods to optimize

### Questions

* APP ORGANIZATION: namespaces, routes, DB structure, naming conventions...

* SECURITY & RELIABILITY. How to improve code quality to reduce the probability for errors or bugs to occur, and/or better track them? How robust are the enrollment and invoicing processes?

* I chose to use one single users table. However, I wonder if it would make more sense to have separate models: User, Teacher, Student.

* OPTIMIZATION. A problem I am regularly facing is that my methods end up generating a high number of queries (see for instance the Attendance model). How could these methods be optimized?

* Does it make sense to keep two separate controllers, for instance ResultController and ResultCrudController? In some cases all methods have been merged into one (CourseCrudController for instance, includes methods that go beyond the scope of Backpack/CRUD). Which approach is better?

* I'd like to filter the output of ResultCrudController by period. However, I don't know how to do this: the relationship between `Result` and `Period` is 3 levels deep: Result -> Enrollment -> Course -> Period.

* TESTS. Even though many are still missing, are the existing tests relevant? In many cases it would make sense to test the UI; however errors occur (see for instance `CoursesTest.php`)