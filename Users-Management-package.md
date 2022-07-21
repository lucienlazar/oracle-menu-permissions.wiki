` function get_roles_permissions(
    pi_user_id in integer) return varchar2 as
    permissions varchar2(100);
  begin
    -- parse the roles set to the user
    for r in (select role_id 
                from users_roles 
               where user_id = pi_user_id) loop
      -- get the permissions on menu items set per role for the given role
      permissions := permissions || get_role_permissions(r.role_id);
    end loop;  
    return permissions;
  end;`