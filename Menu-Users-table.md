The menu users table stores the special permissions on menu items for each user.

Its columns are:
* menu item id - foreign key to menu item id in the [menu items table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Menu-Items-table)
* user id - foreign key to user id in the [users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-table)

The primary key is a combination of menu item id and role id.

![menu users](https://user-images.githubusercontent.com/11984161/180237139-3635301e-1798-4dbd-ab2b-3a638e6fa59a.jpg)
