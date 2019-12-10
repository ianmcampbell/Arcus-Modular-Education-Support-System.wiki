### Where to find it: http://a-mess.org/TableUpdater/

# Functions of TableUpdater app.R
This app has two main functions.

1. Update the ModuleTable.csv file
2. Retrieve any lessons from the Lesson repository and `ln -s` them into the top level server directory so they can be served as lessons.  

## ModuleTable.csv
When `/srv/shiny-server/UpdateTable/app.R` is launched, it importantly issues the following system command on the server. 

`git -C /srv/shiny-server/ModuleTable reset --hard`
`git -C /srv/shiny-server/ModuleTable pull`

The first command discards any changes on the server that may have come into conflict with the repository. The second retrieves any updates from the Github repository. This minimizes the chances for conflicts.

The user is presented with 4 text boxes to add a new line to the file. Checks on the input are as follows:

1. Lesson Key must be an intger between 101 and 999 and not previously in the table.
2. Group must contain only letters and spaces.
3. Title must contain only letters, numbers and spaces.
4. Path must begin and end in "/" and may only contain those two "/"s. It may otherwise only contain letters and dashes. 

If the input passes these filters, it is appended to the table contents and presented for review. The user can press "Commit" to finish their addition. 

The result is written to the local copy of ModuleTable.csv in `/srv/shiny-server/ModuleTable/ModuleTable.csv`. Note that this file is symbolically linked also to `/srv/shiny-server/Lesson-Generator/ModuleTable.csv`, `/srv/shiny-server/Personalized-Lesson-Plan/ModuleTable.csv` and `/srv/shiny-server/list/ModuleTable.csv`.

After the file is written, the change is pushed to the ModuleTable repo with the following system commands:

```
git -C /srv/shiny-server/ModuleTable/ add ModuleTable.csv
git -C /srv/shiny-server/ModuleTable/ -c user.name="a-mess-bot" -c user.email="a-mess-bot@a-mess.org" commit -m "Commit from web app."
git -C /srv/shiny-server/ModuleTable/ push
```

## Retrieve Lesson Updates
Lessons are cloned from the Lesson repository at the time of the docker image build into `/srv/shiny-server/Lessons`. These Lesson folders are symbolically linked into the top level server directory. This is because of a limitation of Shiny Server that app folders **must** be in the top level directory.

TableUpdater has a button to pull updates from the repository. When pressed, it issues the following commands. 

```
git -C /srv/shiny-server/Lessons/ reset --hard
git -C /srv/shiny-server/Lessons/ pull
ln -s /srv/shiny-server/Lessons/* /srv/shiny-server
```
This pulls updates from the repo, discarding any local conflicts. Then, the lessons are symbolically linked into the top level server directory. Any existing links generate errors, which are ignored. 