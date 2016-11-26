# Filters

## view_admin_as_role_defaults_meta

`view_admin_as_role_defaults_meta`  
Since: 1.4  
Change the meta_keys to use for role defaults.

By default it uses the following meta keys:  
_"%%" stands for a wildcard which could be anything._

* admin_color   »   The admin color
* rich_editing   »   Enable/Disable rich editing
* metaboxhidden_%%   »   Hidden metaboxes
* meta-box-order_%%   »   Metabox order and locations
* closedpostboxes_%%   »   Hidden post boxes
* edit_%%_per_page   »   Amount of items per page in edit.php pages
* manage%%columnshidden   »   Hidden columns in edit.php pages
* screen_layout_%%   »   Screen layout (number of columns)

The following meta keys are forbidden:  
_"%%" stands for the table prefix_

* vaa-view-admin-as   »   Meta value for this plugin
* %%capabilities   »   The user’s capabilities
* %%user_level   »   The user’s user level
* session_tokens   »   The user’s session tokens
* nickname   »   The user’s nickname
* first_name   »   The user’s first name
* last_name   »   The user’s last name
* description   »   The user’s description

**Parameter 1:** array of meta keys. (format: meta_key => meta_key)  
**Return:** array of meta keys.

**Example:**

```php
add_filter( 'view_admin_as_role_defaults_meta', 'my_vaa_meta_filter' );
function my_vaa_meta_filter( $metakeys ) {
	// Adding a new meta key
	$metakeys[] = 'new_meta_key';
	// Removing a new meta key
	unset( $metakeys['rich_editing'] );
	// Always return the metakeys!!
	return $metakeys;
}
```

***

## view_admin_as_superior_admins

`view_admin_as_superior_admins`  
Since: 1.5.2  
Give admins the capability to view and edit other admins

Please note that a superior admin also needs to pass the check for is_super_admin() for this to work.  
[is_super_admin()](https://developer.wordpress.org/reference/functions/is_super_admin/)

**Parameters:** none.  
**Return:** Integer or array of integers.

**Example:**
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

## view_admin_as_view_expiration  

Since: 1.6.2  
Change expiration time for view meta  
**Parameters:** integer: 86400 (one day in seconds)  
**Return:** Integer (seconds)