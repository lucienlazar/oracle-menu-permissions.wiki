The users management package has three procedures: 
* add role that adds a role in the [roles table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#roles-table)
* add user that adds a user in the [users table](https://github.com/lucienlazar/oracle-menu-permissions/wiki/Users-and-Roles-tables#users-table)
* set user role that sets a role to a user

# Procedure add role 

Parameters:

  * pi_role_name in varchar2 – name of the role

Call example:

  * begin 
    users_management.add_role('Junior Salesman'); 
  end;

![add role](https://user-images.githubusercontent.com/11984161/180248276-872db916-3623-406e-a4f5-c97596413a78.jpg)

# Procedure add user 

Parameters:

  * pi_user_name in varchar2 – name of the user
  * pi_user_mail in varchar2 – mail of the user
  * pi_user_login in varchar2 – login of the user

Call example:

  * begin 
    users_management.add_user('Chris', 'chris@sales.com', 'chris');
  end;

![add user](https://user-images.githubusercontent.com/11984161/180248304-fc9bb298-c7ee-4861-9721-1781ddce24a0.jpg)

# Procedure set user role

Parameters:

  * pi_user_id in integer – user id
  * pi_role_id in integer – role id

Call example:

  * begin 
    users_management.set_user_role(1, 1);
  end;

![set user role](https://user-images.githubusercontent.com/11984161/180248342-6d74f5b5-c3d2-46dc-846a-c173e8e6c1f9.jpg)
