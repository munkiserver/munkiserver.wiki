## Background

The [NGINX](https://www.nginx.com/) Application Platform includes NGINX Plus for load balancing and application delivery, the NGINX WAF for security, and NGINX Unit to run the application code, all monitored and managed by the NGINX Controller.

## Installation Instructions

### Homebrew
HomeBrew is a package manager for OS X that allows you to install various Unix applications. If you have not installed it, this is the first step.

To install, execute the command shown below:

`/usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)"`

OS X will prompt you to first install Xcode Command Line Tools (if it's not already installed).

### Nginx
Nginx, is a lightweight and easily configurable alternative to Apcahe

To install and launch Nginx on startup, execute the commands shown below:

`brew install nginx`
`sudo brew services start nginx`

### PHP
To use PHP with Nginx we will use PHP-FPM. Here, we will use PHP 7.2, but you can easily choose any other version:

`brew install php72`

### MySQL
Last thing to do is install and launch MariaDB:

`brew install mariadb`
`brew services start mariadb`

And complete the installation by setting a root password for MySQL:

[HomeBrew](https://brew.sh/)