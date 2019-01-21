## Before audit
* tests...
* clean and reorganize models and controllers
* hightlight methods to optimize

### Questions

- APP ORGANIZATION: namespaces, routes, DB structure...

- SECURITY. While not a 'sensible' app, invoices are generated through the app. I need an assessment of how robust the enrollment and invoicing processes are. Also, I'd like to know how I can make the app more robust in general (reduce the probability for errors or bugs to occur, and/or better track them).

- MAINTAINABILITY: I chose Laravel with the idea of keeping this framework, so I don't mind using Eloquent within my models, and not using interfaces, etc. However, I want the code to be robust and easy to maintain. I'd like to know how I can improve the clarity and reliability of my code.
* I chose to use one single users table. However, I wonder if it would make more sense to have separate models: User, Teacher, Student.

* A problem I am regularly facing is that my methods end up generating a high number of queries (see for instance the Attendance model). How can I optimize these methods?