# Welcome to the yannkins wiki!
***

## What is Yannkins ?
Yannkins is a project which aim is to provide easy continuous integration service for Linux. I plan to make it work with cron and a web server, for example Apache httpd.

Projects will be configured in text files located in directory ${YANNKINS_DIR}/projects/.

One cron task will perform projects analysis : svn checkout/update or git clone/pull, compilation, units tests, ... defined in projects' configuration files.

A second cron task will execute the program to generate HTML reports with the logs of the analysis. 

## What is already available ?
The project is just beginning, so is not still completed.

For now there is only the program "cree_page" to create the html report pages. It is not usable lonely because this program needs the logs of the tasks to generate the report.

