Missing a package? Shiny apps cannot install packages on the fly.

1. Log into the server as the shiny user. Note that the administrator will have to add your SSH public key to the known hosts: ssh shiny@www.a-mess.org -p 4000
2. Install the package from the command line: R -e "install.packages('lsr')"