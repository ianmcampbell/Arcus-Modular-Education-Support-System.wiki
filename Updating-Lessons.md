
To update all Lessons on the A-MESS server:

1. Execute the following code to download all of the files from the Lessons repo to the server: `curl https://codeload.github.com/braunsb/Lessons/tar.gz/master | tar -C /srv/shiny-server/ -xz --strip=1 Lessons-master/`		
3. Execute the following code to update the server's copy of the repo: `git -C /srv/shiny-server/Lessons/ pull`.   
4. If you have changed the name of any files, you will need to manually remove any old files from the server. Log into the server as the shiny user. Navigate to the directory where the lesson is located and use the `rm` command to delete any extraneous files. 

[DO NOT USE THIS METHOD YET—USE THE PREVIOUS ONE
1. Commit the changes to the master branch of the https://github.com/braunsb/Lessons repo.
2. Visit [http://www.a-mess.org/TableUpdater/](http://www.a-mess.org/TableUpdater/) and press the "Pull Lesson Updates from GitHub" button.] 

Still having issues? Check the Logs.

1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
2. Move to the log directory with `cd /var/log/shiny-server/`.
3. Identify the log file of the lesson that is having problems and read it with `more`. For example `more sb-two-sample-t-test-shiny-20191108-153547-34411.log`

Missing a package? Shiny apps cannot install packages on the fly.
1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
2. Install the package from the command line: `R -e "install.packages('lsr')"` Note that you should replace `lsr` with your package name. 
3. Notify the administrators so that the package can be added to the server startup script. 

Having a cache issues after an update? If the content in question is coded into `app.R`:
1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
2. Navigate to the directory containing the `app.R` file.
3. Touch the file to invalidate the cache: `touch app.R`

If the content in question is coded into an Rmarkdown document (`.Rmd`):
1. Log into the server as the root user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh root@www.a-mess.org -p 4000`
2. Restart the shiny-server service with `systemctl restart shiny-server.service`
3. NOTE: All users connected to the server will be disconnected. It takes a few seconds for the service to become available again. 