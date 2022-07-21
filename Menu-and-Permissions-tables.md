This section has three tables: 
* [menu items table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-items-table) that stores the menu in the application
* [menu roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-roles-table) that stores the permissions on menu items for each role
* [menu users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-and-Permissions-tables#menu-users-table) that stores the special permissions on menu items for each user

# Menu Items table

The menu items table stores the menu items in the application.

Its columns are:
* menu item id primary key populated from sequence
* menu item parent id - the parent menu item id
* menu item order - the order of the menu items under the same parent
* menu item label

![menu items](https://user-images.githubusercontent.com/11984161/180235754-2cd45df0-add7-42ff-9a17-1cca8f4eaf54.jpg)

# Menu Roles table

The menu roles table stores the permissions on menu items for each role.

Its columns are:
* menu item id - foreign key to menu item id in the menu items table
* role id - foreign key to role id in the roles table

The primary key is a combination of menu item id and role id.

![menu items](https://user-images.githubusercontent.com/11984161/180236382-a09f24e1-680c-414a-8a95-a760adecaf24.jpg)

# Menu Users table

The menu users table stores the special permissions on menu items for each user.

Its columns are:
* menu item id - foreign key to menu item id in the menu items table
* user id - foreign key to user id in the users table

The primary key is a combination of menu item id and role id.

![menu users](https://user-images.githubusercontent.com/11984161/180237139-3635301e-1798-4dbd-ab2b-3a638e6fa59a.jpg)
