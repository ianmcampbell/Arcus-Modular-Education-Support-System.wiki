Lessons must be served as a Shiny app from their own directory of the server. In the file system, this is the /srv/shiny-server/ directory.

Lessons content generally is a markdown document with or without LearnR support. Alternatively, lessons may simply be links to other places on the web. 

To create a new lesson to be served on the A-MESS server:
1. Place the lesson’s .Rmd or .md file in to a directory in the top level directory of the https://github.com/braunsb/Lessons repo.
2. Add a new line to the ModuleTable.csv file in the https://github.com/braunsb/Lessons repo. Directory names are case sensitive. Insure no quotation marks nor extra commas or spaces are added.
3. Commit the changes to the master branch of the https://github.com/braunsb/Lessons repo.
4. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
5. Change directory to /srv/shiny.
5. Execute the following code to download the new files and updated ModuleTable.csv file to the server: `curl https://codeload.github.com/braunsb/Lessons/tar.gz/master | tar -C /srv/shiny-server/ -xz --strip=1 Lessons-master/`