## view_admin_as

`view_admin_as`  
Since: 1.5.1

Capability for non-admin users to enable limited access to this plugin (they won’t be able to view or edit equal or admin users and roles).

This capability requires the `edit_users` capability (+ `manage_network_users` for multisite installations)

**Use with care!**

## view_admin_as_role_defaults

`view_admin_as_role_defaults`  
Since: 1.5.2

Grant access to the role defaults module for non-admin users.  
This capability needs to be accompanied by `view_admin_as`

## view_admin_as_role_manager

`view_admin_as_role_manager`  
Since: 1.7

Grant access to the role manager module for non-admin users.  
This capability needs to be accompanied by `view_admin_as`