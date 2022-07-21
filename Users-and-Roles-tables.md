This section has three tables: 
* [users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#users-table) that stores the users in the application
* [roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#roles-table) that stores the roles in the application
* [users roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#users-roles-table) that stores the roles for each user

# Users table

The users table stores the users in the application.

Its columns are:
* user id primary key populated from sequence
* user name
* user mail
* user login

![users](https://user-images.githubusercontent.com/11984161/180233211-97ccd388-ce86-48ef-a9d2-8fcc17cad715.jpg)

# Roles table

The roles table stores the roles in the application. A user can have one or more roles. Each role has a set of permissions on menu items.

Its columns are:
* role id primary key populated from sequence
* role name

![roles](https://user-images.githubusercontent.com/11984161/180233864-715afb32-4868-4ac5-b4fa-1ce8132483e7.jpg)

# Users Roles table

The roles table stores the roles for each user. A user can have one or more roles.

Its columns are:
* user id - foreign key to user id in users table
* role id - foreign key to role id in roles table

The primary key is the combination of user id and role id.

![users roles](https://user-images.githubusercontent.com/11984161/180234331-a0650f9c-8a84-4ff6-bd8f-f95ce13f3773.jpg)
