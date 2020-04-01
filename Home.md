# Welcome to the View Admin As wiki!
Last updated for version 1.8.6

## Getting started:

* [Installation](https://github.com/JoryHogeveen/view-admin-as/wiki/Installation)
* [FAQ](https://github.com/JoryHogeveen/view-admin-as/wiki/FAQ)
* [Module: Role Defaults](https://github.com/JoryHogeveen/view-admin-as/wiki/Role-Defaults)
* [Module: Role Manager](https://github.com/JoryHogeveen/view-admin-as/wiki/Role-Manager)

## API Documentation

* [Actions](https://github.com/JoryHogeveen/view-admin-as/wiki/Actions)
* [Filters](https://github.com/JoryHogeveen/view-admin-as/wiki/Filters)
* [PHP API](https://github.com/JoryHogeveen/view-admin-as/wiki/PHP-API)
* [Custom capabilities](https://github.com/JoryHogeveen/view-admin-as/wiki/Custom-capabilities)

## General info
* [Compatibility & Integrations](https://github.com/JoryHogeveen/view-admin-as/wiki/Compatibility-&-Integrations)
* [Complete changelog](https://github.com/JoryHogeveen/view-admin-as/wiki/Changelog)

### You can find me here:
*	[Keraweb](http://www.keraweb.nl/ "Keraweb")
*	[Keraweb @ Slack](https://keraweb.slack.com/ "Keraweb") (User `keraweb`)
*	[LinkedIn](https://nl.linkedin.com/in/joryhogeveen "LinkedIn profile")

### Developer notes
This plugin will only be useful for admins (network super admins or regular admins). It will not add functionalities for other roles unless you specifically apply custom capabilities for those users.
Also keep in mind that switching to users that have equal roles is disabled. (regular admins to regular admins + super admins to super admins)

I’ve created this at first for myself since I’m a developer and often need to see the outcome on roles which my clients use.

So, when you are developing a plugin or theme that does anything with roles or capabilities you can use this plugin to easily check if everything works.
No more hassle of creating test users and constantly logging out and in anymore!

This plugin is also useful to support your clients and/or users. For example; make screen display presets of the edit and overview pages before you let them log in.