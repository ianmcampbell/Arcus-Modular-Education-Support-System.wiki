Lessons must be served as a Shiny app from their own directory of the server. In the file system, this is the /srv/shiny-server/ directory.

Lessons content generally is a markdown document with or without LearnR support. Alternatively, lessons may simply be links to other places on the web. 

To create a new lesson to be served on the A-MESS server:
1. Place the lesson’s .Rmd or .md file in to a directory in the top level directory of the https://github.com/braunsb/Lessons repo.
2. Add a new line to the ModuleTable.csv file using the web app at [http://www.a-mess.org/TableUpdater/](http://www.a-mess.org/TableUpdater/). Directory names are case sensitive. 
3. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: `ssh shiny@www.a-mess.org -p 4000`
4. Execute the following code to update the server's copy of the repo, including the new lesson: `git -C /srv/shiny-server/Lessons/ pull`