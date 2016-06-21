# Welcome to the yannkins wiki!

## What is Yannkins ?
Yannkins is a project which aim is to provide easy continuous integration service for Linux. It can work with cron and a web server.
Projects will be configured in text files located in directory ${YANNKINS_DIR}/projects/.
One cron task will perform projects analysis : svn checkout/update or git clone/pull, compilation, units tests, ... defined in projects' configuration files. After the analysis are executed, HTML reports are generated with the logs of the analysis.

## What is already available ?
For now the analysis is perform by a shell script, because it was easy to make it this way.
Then the program "cree_page" can create the html report pages. It is not usable lonely because this program needs the logs of the tasks to generate the report.
SVN and GIT are supported.

## How to get started ?

* First download the source code

> git clone https://github.com/thaddeus002/yannkins.git

* Compile source

> cd yannkins; make; make install

* Configure a project

Define a environment variable YANNKINS_HOME to point to the working directory for Yannkins.
Create directories `${YANNKINS_HOME}/projets`, `${YANNKINS_HOME}/log`, `${YANNKINS_HOME}/svn`, and `${YANNKINS_HOME}/www`. This last can be a symbilic link to `/var/www/html`.
Then create a file describing your project. Your can inspire yourself with the example `yannkins/projects/fheroes2` in yannkins' repository.

* Launch the analyse

Launch the script `analyse.sh`.

* View the results

A the end of analyse, you must find html files in `${YANNKINS_HOME}/www`. Open index.html in a browser to access the list of yours projects, with links to projects' pages.
You may want to put the task `/usr/local/bin/analyse.sh` in a crontab to execute it automatically.
