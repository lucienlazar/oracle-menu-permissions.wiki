Oracle Menu Permissions data model and PL/SQL framework has six tables and two packages.

The six tables are:
* [menu items table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-items-table) that stores the menu in the application
* [menu roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-roles-table) that stores the permissions on menu items for each role
* [menu users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-users-table) that stores the special permissions on menu items for each user
* [users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#users-table) that stores the users in the application
* [roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#roles-table) that stores the roles in the application
* [users roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#users-roles-table) that stores the roles for each user.

The two packages are:
* [users management package](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-Management-package) that contains the procedures that add roles, add users and set roles to users
* [menu management package](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-Management-package) that contains the procedures and functions that add menu items, set permissions on the menu items and return the permissions on menu items.

You can download and run the <a href="https://github.com/lucienlazar/oracle-menu-permissions/blob/main/objects.sql">objects.sql</a> script that creates all the objects contained by the framework. 