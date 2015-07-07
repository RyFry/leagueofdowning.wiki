##Connect to Rackspace server
In order to use and make changes to the site, the first thing you need to do is ssh into the server from rackspace. In this case we set up one user for everyone to log in with, foo, and the IP address for the server is `104.239.228.16` 
We tried adding ssh keys to the allowed keys file for everyone but it wasn't working. So we went into the settings and enabled password login, so as long as everyone knows the foo password they can login. Foo was the one user we made when setting up the server with the secure.sh script.

Once inside the server you must navigate into the myvenv folder which is where all the work is done. 

##Navigating the server
Once you are inside the server, and in the virtual environment then you have to navigate into the leagueofdowning folder which contains all the files we need to run and the folder that is linked to our github repo.

##Updating the files
Once you are in this folder, it is good practice to do a git pull so you can update all the files on the server with anything anyone might have updated on the github. This way you have the most up to date files to use. Inside this folder you will find an app folder which is the folder where our project files our located, and is the name of the project we specified when we created one in django with `django-admin startproject app`

##Starting the Server
In order to start the server to allow users to navigate the website online, you have to do two steps. The first step is to open port 80 to allow people to connect to the site. You do this by typing the command `sudo ufw allow 80`

After you open port 80, you need to actually start the server `sudo python3 manage.py runserver 0.0.0.0:80` 

Once you run this command, the site will be live. Any changes you start making to files on the server will start showing up on the site in real time. You do need to leave the command prompt open that you did the `runserver` command on. If you would like to edit files just open a new window and leave the other one open so the site will stay live.
