## Before audit
* tests...
* clean and reorganize models and controllers
* hightlight methods to optimize

### Questions

* I chose to use one single users table. However, I wonder if it would make more sense to have separate models: User, Teacher, Student.

* A problem I am regularly facing is that my methods end up generating a high number of queries (see for instance the Attendance model). How can I optimize these methods?