1. Change the name of the curriculum’s file in the https://github.com/ianmcampbell/Curricula repo.
2. Change the name of the file in the CurriculaTable.csv file in the https://github.com/ianmcampbell/Curricula repo.
3. Commit the changes to the master branch of the https://github.com/ianmcampbell/Curricula repo.
4. Log into the server as the shiny user: `ssh shiny@www.a-mess.org -p 4000`
5. Execute the following code to download the new curricula files to the server: `curl https://codeload.github.com/ianmcampbell/Curricula/tar.gz/master | tar -C /srv/shiny-server/Personalized-Learning-Plan/curricula/ -xz --strip=1 Curricula-master/`
6. Execute the following code to update the CurriculaTable.csv: `curl https://codeload.github.com/ianmcampbell/Curricula/tar.gz/master | tar -C /srv/shiny-server/ -xz --strip=1 Curricula-master/CurriculaTable.csv`
