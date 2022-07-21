The menu roles table stores the permissions on menu items for each role.

Its columns are:
* menu item id - foreign key to menu item id in the [menu items table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-Items-table)
* role id - foreign key to role id in the [roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Roles-table)

The primary key is a combination of menu item id and role id.

![menu items](https://user-images.githubusercontent.com/11984161/180236382-a09f24e1-680c-414a-8a95-a760adecaf24.jpg)
