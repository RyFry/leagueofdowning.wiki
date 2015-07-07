##Connect to Rackspace server
In order to use and make changes to the site, the first thing you need to do is ssh into the server from rackspace. In this case we set up one user for everyone to log in with, foo, and the IP address for the server is `104.239.228.16` 
We tried adding ssh keys to the allowed keys file for everyone but it wasn't working. So we went into the settings and enabled password login, so as long as everyone knows the foo password they can login. Foo was the one user we made when setting up the server with the secure.sh script.

Once inside the server you must navigate into the `my-venv` directory which is where all the work is done. 

##Navigating the server
Once you are inside the server, and in the virtual environment (i.e. the `my-venv` directory), you then have to navigate into the `leagueofdowning` directory. This directory contains all the files we need to run and the directory that is linked to our GitHub repo.

##Updating the files
Once you are in this directory, it is good practice to do a `git pull` so you can update all the files on the server with anything anyone might have updated on the GitHub. This way you have the most up-to-date files to use. Inside this directory you will find an `app` directory, which contains all of our project files, and is the name of the project we specified when we created one in django with `python3 manage.py startapp leagueofdowning`.

##Starting the Server
In order to start the server to allow users to navigate the website online, you have to do two steps. The first step is to open port 80 to allow people to connect to the site. You do this by executing the command `sudo ufw allow 80`.

After you open port 80, you need to actually start the server. You can start the server with `sudo python3 manage.py runserver 0.0.0.0:80`, but if you start the server using this method, you cannot close the terminal. If you quit the terminal with this method, the server will shutdown with the terminal. To remedy this, we created a script called `nohupserver.sh` (located in the root directory of the project, outside of `app`), which contains the command `sudo nohup sudo python3 manage.py runserver 0.0.0.0:80`. This command starts the server in a process that is not a child of the current running terminal, so that once the command is executed, the server will run until either: the Rackspace machine is restarted, the process is killed, or the server crashes due to breaking some scripts during editing. 

Once you run this command (or the script), the site will be live. Any changes you start making to files on the server will start showing up on the site in real time. You do need to leave the command prompt open that you did the `runserver` command on (unless you used `nohupserver.sh`).
