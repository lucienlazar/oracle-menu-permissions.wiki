The roles table stores the roles for each user.

A user can have one or more roles.

Its columns are:
* user id - foreign key to user id in [users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-table)
* role id - foreign key to role id in [roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Roles-table)

The primary key is the combination of user id and role id.

![users roles](https://user-images.githubusercontent.com/11984161/180234331-a0650f9c-8a84-4ff6-bd8f-f95ce13f3773.jpg)
