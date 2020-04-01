This plugin will work with most other plugins but these are tested:

- [Advanced Access Manager](#advanced-access-manager) *(Pro version not verified)*
- bbPress
- BuddyPress
- [Dark Mode](#dark-mode)
- [Genesis Framework](#genesis-framework) *(and probably other theme frameworks)*
- [Google Site Kit](#google-site-kit)
- [Gravity Forms](#gravity-forms)
- [Groups 2.1+](#groups)
- [Pods Framework 2.0+](#pods-framework-20)
- [Members](#members)
- [Restrict User Access 0.13+](#restrict-user-access-013) *(Custom integration: adds a view type for access levels)*
- [User Roles and Capabilities](#user-roles-and-capabilities)
- [User Role Editor](#user-role-editor) *(Pro version not verified)*
- [User Switching](#user-switching) *(Not sure why you'd want this but yes, switch-ception is possible!)*
- [WP Admin UI Customize 1.5.11+](#wp-admin-ui-customize-1511)
- [WPFront User Role Editor](#wpfront-user-role-editor)
- [Yoast SEO](#yoast-seo)

# Details:

## Advanced Access Manager
https://wordpress.org/plugins/advanced-access-manager/  
**since 1.6.3**  

## Dark Mode
https://wordpress.org/plugins/dark-mode/  
**since 1.8.4**  
Added dark mode CSS  

## Genesis Framework
http://my.studiopress.com/themes/genesis/  
*(and probably other theme frameworks)*  
**since 1.3.3**  
Changed `init` hook to `plugins_loaded` for theme support  

## Google Site Kit
https://wordpress.org/plugins/google-site-kit/  
**since 1.8.6**  
- [x] capability list

## Gravity Forms
http://www.gravityforms.com/  
**since 1.7.1**  
- [x] capability list

## Groups 2.1+
https://wordpress.org/plugins/groups/  
**since 1.7.2**  
Integration not 100%.  
More info: [#11](https://github.com/JoryHogeveen/view-admin-as/issues/11)  

## Pods Framework 2.0+
https://wordpress.org/plugins/pods/  
**since 0.1**  
has its own capability management to determine if the current user is an admin or not. I've used the build in capabilities from Pods to determine whether to show the Pods menu when you are in an other view.  
- [x] capability/admin checks  

**since 1.6**  
- [x] capability list (filter: `members_get_capabilities`)

## Members
https://wordpress.org/plugins/members/  
**since 1.2.2**  
- [x] Support for multiple roles per user.

**since 1.6**  
- [x] capability list (filter: `members_get_capabilities`)
- [x] capability groups
- [x] access restrictions

## Restrict User Access 0.13+
https://wordpress.org/plugins/restrict-user-access/  
**since 1.6.4**  
Issue: [#31](https://github.com/JoryHogeveen/view-admin-as/issues/31)  
Integrated with the access levels as a new view type  

**since 1.7.2**  
RUA update required! v0.15.1 - https://github.com/intoxstudio/restrict-user-access/pull/11

## User Roles and Capabilities
https://wordpress.org/plugins/user-roles-and-capabilities/  
**since 1.7.1**  
- [x] capability list

## User Role Editor
https://wordpress.org/plugins/user-role-editor/  
_Note: Pro version not verified_  
**since 1.2.2**  
- [x] Support for multiple roles per user.

**since 1.6**  
- [x] capability list (filter: `members_get_capabilities`)

**since 1.6.4**  
- [x] capability groups

## User Switching
https://wordpress.org/plugins/user-switching/  
Not sure why you'd want this but yes, switch-ception is possible!

## WP Admin UI Customize 1.5.11+
https://wordpress.org/plugins/wp-admin-ui-customize/  
VAA broke the admin bar editor due to form elements.  
See: https://github.com/gqevu6bsiz/WP-Admin-UI-Customize-test/pull/1  
See: https://github.com/gqevu6bsiz/WP-Admin-UI-Customize-test/pull/2  

## WPFront User Role Editor
https://wordpress.org/plugins/wpfront-user-role-editor/  
**since 1.6**  
- [x] capability list (filter: `members_get_capabilities`)
- [ ] capability groups (not possible)

## Yoast SEO
https://wordpress.org/plugins/wordpress-seo/  
**since Yoast SEO 5.8+: [WPSEO/#7937](https://github.com/Yoast/wordpress-seo/pull/7937)**  
- [x] capabilities (filter: `members_get_capabilities`)

**since Yoast SEO 8.3+: [WPSEO/#9365](https://github.com/Yoast/wordpress-seo/pull/9365)**
- [x] use `wpseo_get_capabilities()`