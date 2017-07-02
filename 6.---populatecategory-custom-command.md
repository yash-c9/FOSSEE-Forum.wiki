A custom command is build to populate databse specifically FossCategory table to start the execution of the project.
After applying all the migrations following command has to be run on the system
**python manage.py populatecategory**


The category names are written in file category_names.txt. It contains category name and email seperated by a comma.
This file  is read by website/management/commands/populatecategory.py and the table in database is populated.
