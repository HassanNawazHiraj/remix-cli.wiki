# SSH
## `remix add-ssh-key`
allow you to add ssh keys to the server that can be used to login

## `remix start-ssh-server`
This starts the ssh server. useful when connecting to a github repo

## `remix generate-ssh-key`
generates a key that you can use as deploy key for github

## `remix remove-ssh-key`
delete generated ssh key by name

## `remix show-ssh-keys`
Shows ssh keys


# Nginx

## `remix edit-nginx-config`
Open the nginx config file for current folder. It detects the project if you are in the project's folder i.e, /var/www/byteremix.com, then it will load /etc/nginx/sites-available/byteremix.com. If you are in some other folder then cli will prompt for project name.

## `remix show-nginx-config`
Shows the nginx config for current folder. If not in a project folder then asks for name of project.

## `remix reload-nginx`
reloads nginx config. Useful after modifying nginx files.

# Services installation
## `remix install-nginx`
Installs nginx and adds http/https to firewall

## `remix install-composer`
> Requires php installation

Installs composer

## `remix install-php`
Installs specified php version then switches to that php version for cli. Also optionally asks user if they want to modify the default nginx config to serve php then clears `/var/www/html` and add a index.php with `phpinfo();`

## `remix install-laravel-php-extensions`
Installs & enables the most common php extensions that laravel needs


## `remix install-lemp`
Installs LEMP stack. Which is:
* Linux
* Nginx
* Mysql
* PHP

## `remix install-mysql`
Installs Mysql and performs security setup to make it secure.

# Setup
## `remix setup`
Refer to [https://github.com/HassanNawazHiraj/server-setup-automation/wiki/Getting-started](getting started) page on wiki for detailed overview. This is setup for fresh server provision

## `remix setup-cli`
creates a cli for all bash scripts i.e, `remix`

## `remix setup-php-site`
> Requires php installation

Creates a folder for the php app in /var/www. Sets up nginx config for it. Creates SSL certificates for https. Adds placeholder index.php in the new php app. Then outputs the url when done.


## `remix setup-repo-for-site`
> deprecated

## `remix setup-ssh`
Installs and enables firewall with ssh ports. Then asks you if you want to add a ssh key.

## `remix first-time-laravel-setup`
Used to perform common steps after cloning a laravel repo to php app.

## `remix create-user`
create a new user. allow it sudo access. make it owner of /var/www & /home/$USER. Also copies over .ssh folder from root to this folder.

# RemixCLI
## `remix help`
shows all available commands

## `remix update`
updates the cli




