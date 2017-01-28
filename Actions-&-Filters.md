# Filters

### `view_admin_as_role_defaults_meta`  
**Since 1.4**  
Change the meta_keys to use for role defaults.
```
@param   array  $meta  Default metadata
@return  array  $meta
```

By default it uses the following meta keys:  
_`%%` stands for a wildcard which could be anything._
```
admin_color            »  The admin color
rich_editing           »  Enable/Disable rich editing
metaboxhidden_%%       »  Hidden metaboxes
meta-box-order_%%      »  Metabox order and locations
closedpostboxes_%%     »  Hidden post boxes
edit_%%_per_page       »  Amount of items per page in edit.php pages
manage%%columnshidden  »  Hidden columns in edit.php pages
screen_layout_%%       »  Screen layout (number of columns)
```

The following meta keys are forbidden:  
_`%%` stands for the table prefix_
```
vaa-view-admin-as  »  Meta value for this plugin
%%capabilities     »  The user’s capabilities
%%user_level       »  The user’s user level
session_tokens     »  The user’s session tokens
nickname           »  The user’s nickname
first_name         »  The user’s first name
last_name          »  The user’s last name
description        »  The user’s description
```
**Examples:**

```php
add_filter( 'view_admin_as_role_defaults_meta', 'my_vaa_meta_filter' );
function my_vaa_meta_filter( $metakeys ) {
	// Adding a new meta key:
	$metakeys['new_meta_key'] = true; // Or anything that parses to true
	// Removing a new meta key
	unset( $metakeys['rich_editing'] );
	// Always return the metakeys!!
	return $metakeys;
}
```

***

### `view_admin_as_superior_admins`  
**Since: 1.5.2**  
Give admins the capability to view and edit other admins
```
@param  array
@return array requires a returned array of user ID's
```

**Note: Super admins only!**  
All returned user ID's will be validated with [`is_super_admin()`](https://developer.wordpress.org/reference/functions/is_super_admin/)

**Examples:**
```php
add_filter( 'view_admin_as_superior_admins', 'my_superior_admins' );
function my_superior_admins() {
	// Give user ID 2 superior access
	return 2;
	// Give user ID's 2 and 4 superior access
	return array( 2, 4 );
}
```
**Example 2:**
https://developer.wordpress.org/reference/functions/get_user_by/

```php
add_filter( 'view_admin_as_superior_admins', 'my_superior_admins' );
function my_superior_admins() {
	// Get your user object
	$user = get_user_by( 'email', 'test@your.domain' );
	if ( isset( $user->ID ) ) {
		// Return your user ID
		return $user->ID;
	}
}
```

***

### `view_admin_as_view_expiration`
**Since: 1.6.2**  
Change expiration time for view meta  
```
@param  int  $viewExpiration  86400 (1 day in seconds)
@return int
```
* You can set it to `1` to always clear everything after login
* `0` will be overwritten!

***

### `view_admin_as_view_types`
**Since: 1.6.2**  
Add basic view types for automated use in JS and view data validation
```
@param  array of strings (view types)
@return array of strings (view types)
```
* Menu items require the class `vaa-{TYPE}-item` (through the `add_node()` meta key)
* Menu items require the `rel` attribute for the view data to be send (string or numeric)
* Menu items require the `href` attribute (the node needs to be an `<a>` element), I'd set it to `#`

***

### `view_admin_as_validate_view_data_{TYPE}`
**Since: 1.6.2**  
Validate the data for a view type
```
@param  mixed  unvalidated view data for type
@return mixed  validated view data for type
```

***

### `view_admin_as_get_capabilities`
**Since: 1.5**  
Get all capabilities (also checks for other known plugins)  
```
@param  array  $capabilities
@return array  $capabilities
```

***

### `view_admin_as_add_capabilities`  
*(previously: `_vaa_add_capabilities`)*  
NOTE: ONLY add capabilities used by this plugin!  

**Since: 1.5**  
**Since: 1.6.3** Changed to `view_admin_as_add_capabilities`  
Add capabilities to the list of this plugin's capabilities  
```
@param  array  $capabilities
@return array  $capabilities
```

***

### `view_admin_as_error_page_options`
**Since: 1.6.2**  
Add or remove options to the die handler pages
```
@param  array  $options {
	Required array of arrays.
	@type  array {
		@type  string  $text  The text to show.
		@type  string  $url   The link.
	}
}
@return array
```

***

# Actions

### `vaa_view_admin_as_init`
**Since: 1.5**  
Runs after the main class is initialized and run.
```
@param  VAA_View_Admin_As  $this  The main View Admin As object.
```

### `vaa_view_admin_as_db_update`
**Since: 1.6**  
Fired after main update is finished, hook used to update modules.

### `vaa_view_admin_as_modules_loaded`
**Since: 1.6.2**  
Modules loaded. Hook is used for other modules related to View Admin As.
```
@param  VAA_View_Admin_As  $this  The main View Admin As object.
```

### `vaa_view_admin_as_do_view`
**Since: 1.6.3**  
Fired after main view is set, hook used for modules.
```
@param  array  Current view data
```
_Temporary modifications to the current user are set on priority 99._

### `vaa_view_admin_as_modify_user`  
*(previously: `vaa_view_admin_as_modify_current_user`)*  
**Since: 1.6.3**  
**Since: 1.6.4** Changed to `vaa_view_admin_as_modify_user`  
Fired after main changes to the current/selected user is finished, hook used for modules.
```
@param  WP_User  $user        The modified user object.
@param  bool     $accessible  Are the needed WP_User properties and methods accessible?
```

***

## Admin bar
**Since: 1.5**  

* `vaa_admin_bar_menu` Add items to the VAA admin bar node
* `vaa_admin_bar_menu_before` Add items at the beginning of the VAA admin bar node
* `vaa_admin_bar_info_before` Add items at the beginning of the info group
* `vaa_admin_bar_info_after` Add items at the end of the info group
* `vaa_admin_bar_settings_before` Add items at the beginning of the settings group
* `vaa_admin_bar_settings_after` Add items at the end of the settings group
* `vaa_admin_bar_caps_before` Add items at the beginning of the capabilities group
* `vaa_admin_bar_caps_after` Add items at the end of the capabilities group
* `vaa_admin_bar_roles_before` Add items at the beginning of the roles group
* `vaa_admin_bar_roles_after` Add items at the end of the roles group
* `vaa_admin_bar_users_before` Add items at the beginning of the users group
* `vaa_admin_bar_users_after` Add items at the end of the users group

All actions can be used like the regular `admin_bar_menu` hook  
```
@param  object  WP_Admin_Bar
@param  string  Current root item
```

***

### `vaa_toolbar_menu`
**Since: 1.6**  
Add nodes to our custom toolbar menu (used like the WP Admin Bar and also activates the hooks above)  