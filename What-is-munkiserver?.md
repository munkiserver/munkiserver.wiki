Munkiserver is a Ruby on Rails web application for managing your munki clients. It leverages the powerful tools from the open source project [Munki](https://github.com/munki/munki) from [Walt Disney Animation Studios (WDAS)](https://www.disneyanimation.com/technology/opensource).

Munki is a set of tools that, used together with a webserver-based repository of packages and package metadata, can be used by OS X administrators to manage software installs (and in many cases removals) on OS X client machines.

Clients are in a 1-1 relationship with the server (i.e. each client has their own manifest), making it easy to specify one off installs. However, you can still group clients together using computer groups and apply software bundles to them, thus achieving the same level of functionality as regular manifests in vanilla munki. All configurations (ex: pkginfo, manifests, bundles, etc …) are stored in a backend relational database; there is no flat repo. This adds some complexity however, all management is done through the web application:

* Adding/removing computer clients
* Uploading/editing packages
* Editing manifests
* Assigning user/group permissions
* Viewing which packages have updates (uses www.macupdate.com to check)
* Viewing warranty information
* Install available Apple Software Updates (users don't need to be administrators)
* The list goes on …

Munkiserver is a good solution for environments that require a shared management platform that allows units to share managed installs with each other, as well as control and secure specific managed installs for use in one (or more) unit.

