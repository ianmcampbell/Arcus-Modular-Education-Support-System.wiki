To update all Lessons on the A-MESS server:
1. Commit the changes to the master branch of the https://github.com/braunsb/Lessons repo.
2. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
3. Execute the following code to download all of the files from the Lessons repo to the server: `curl https://codeload.github.com/braunsb/Lessons/tar.gz/master | tar -C /srv/shiny-server/ -xz --strip=1 Lessons-master/`

Note: this also updates the `ModuleTable.csv` file.

Still having issues? Check the Logs.

1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
2. Move to the log directory with `cd /var/log/shiny-server/`.
3. Identify the log file of the lesson that is having problems and read it with `more`. For example `more sb-two-sample-t-test-shiny-20191108-153547-34411.log`

Missing a package? Shiny apps cannot install packages on the fly.
1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
2. Install the package from the command line: `R -e "install.packages('lsr')"` Note that you should replace `lsr` with your package name. 
3. Notify the administrators so that the package can be added to the server startup script. 