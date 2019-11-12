Academico is a school management application, targeted at small schools. It has been developed for a language school.

## Main features
* Course management: create courses, that can be assigned a teacher, a room, evaluation modalities.
* Students management: students have an account. They can be enrolled within courses. They can view their grades.
* Teacher management: teacher schedule, worked hours, leaves...
* Rooms management: schedule
* Reports: number of enrollments, etc.

## Users

La plateforme est accessible à plusieurs types d'utilisateurs :
* administrateurs
* secrétaires (gestion des inscriptions)
* enseignants
* apprenants

Chaque type d'utilisateur aura accès à différentes fonctions correspondant à son profil. Il est également possible d'accorder (ou non) des permissions spéciales à un utilisateur.


## Technical overview
The application largely relies on Backpack for Laravel. The user management is done by Backpack. We rely on roles and permissions to differentiate students and teachers, but all types of users are stored as `User` models.

For an overview of the application structure, see https://github.com/laxsmi/academico/wiki/Models