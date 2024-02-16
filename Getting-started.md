# Server setup
Provision a fresh ubuntu 22.02 server

ssh into your new server as root

##  We will install the cli tool on the server

`cd ~`

`git clone https://github.com/HassanNawazHiraj/server-setup-automation.git cli`

`cd cli`

Now we will make all the bash scripts executeable

`sudo chmod +x *.sh`

## Setup User

`bash setup.sh`

### This script will do the following things:
**sudo update and upgrade**
This basically updates the software libraries on the server

**Do you want to setup firewall (ufw) and only allow ssh port (22)? (recommended) (Y/n)**

This will install ufw if not already installed. Then we will only enable the SSH port (port 22). After this command, your server will only allow port 22. Don't worry, we will later add 80 and other ports. Right now, That's all we need.

> Very important note, Some VPS providers have firewall in their dashboard. Make sure to not use it. Ideally we would only want one firewall service.

Now, You'll be asked to add a public. Its recommended to do so. Read more about how to create a ssh key on your computer [here](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent).

copy the content of your public key into the prompt to add it to server. Once you do, Then you can login to server without password and its more secure.

Then you'll be asked to create a user. This is also recommended. You should not be using a root account to manage your server. 

This will automatically setup the ssh key login for the new user along with permissions.

Now logout and ssh back in as the new user

## Setting up cli
Ideally we want access to this cli everywhere on the server, rather than only on specific folder. Also typing bash with .sh is annoying as well.

Since we logged in as the new user, We will clone the cli into that user's folder.

`cd ~`

`git clone https://github.com/HassanNawazHiraj/server-setup-automation.git cli`

`cd cli`

`sudo chmod +x *.sh`

`bash setup-cli.sh`

Enter keyword to use, leave it empty to use `remix`

**Done!**

Now you can access anywhere in the server using `remix`

Try typing `remix update` or `remix help` to get list of commands

[https://github.com/HassanNawazHiraj/server-setup-automation/wiki/Installing-LEMP-stack](next step) will be install LEMP stack to create php sites