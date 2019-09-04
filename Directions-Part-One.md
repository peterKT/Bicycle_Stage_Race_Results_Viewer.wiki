There are four steps: 

1. Database setup

2. Cut and paste Web page general classification race reports into text file
(This is the only step that is not handled by the helper programs).

3. Massage the data to weed out errors

4. Load text files into database

Each of these steps are described below. 

DATABASE SETUP
Helper programs: create_three_tables.pl, create_results_folder.pl, setup_tables.pl

We will use the helper programs to set up the database. You need to have MySQL installed, in addition to Perl. I am using LibreOffice Calc as well, but you might be able to use any spreadsheet app.

1. Create a database entitled races. You need to know the name of the account that has permission to write to this database. So in MySQL just type 

     CREATE DATABASE races

You're done. You will want to set up a dedicated directory where you can place the four helper PL scripts (along with the viewer: compare_gc.pl). From that point forward, most everything can be done from within that directory.

2. Run create_three_tables.pl
That is, open a termnal window, go to the directory where you placed the helper programs, and simply type ./create_three_tables.pl and hit the enter key. (Again, you will need to chmod the files to make them executable, i.e. chmod 744 create_three_tables.pl). This will create three tables in the races database, one each for riders, countries and teams. Right now, the tables are empty. You will be prompted for the administrator user name and password. 

This is a one-time deal and never needs repeating. Future events you choose to include will simply add their participant names, countries and teams to the existing tables (making sure to check first to avoid making duplicate entries). If you try to run this again, you will get an error saying the tables already exist (no harm done).

3. Run create_results_folder.pl

This will create a folder in your /tmp directory called races. Inside that you will find another directory with a name for the race you are working on. These directories will be used to hold all the files for this particular race. 

You will be prompted for the name of the race to use as the directory name. Please do not use spaces in this name. Use something like TourDeFrance, not Tour de France.  The /tmp directory is being used because we have the best chance of avoiding permissions problems there. MySQL needs access to this directory so you may need to CHMOD the permissions so it can read/write.

If your /tmp directory is like mine, it keeps deleting files every now and then. I guess this is a well-meant task, but it means when you get around to using this location, which is only a temporary holding place before dumping data into MySQL, go ahead and finish up as soon as you can. It shouldn't take more than a few minutes anyway. And keep copies of the original files elsewhere.

IMPORTANT:
chmod -R 777 /tmp/races

4. Create stage one result file.

Later you will create similar files for each day's general classification results in order to record the actual race information, but right now we are only interested in database setup. After getting the file in shape, you need to put a copy into the directory just created which is in your new /tmp/races directory.

To create the file, go to the report for the first stage of the multi-day event on the one of the popular results Web sites. I use the results available at cyclingnews.com, however note that as of their reporting on the 2019 Vuelta, the results are presented in such a manner that you cannot simply cut and paste them as described below. You need to change your page-style 'View' in Firefox to "No Style" instead of "Basic Page Style." Then you can cut and paste normally. These settings are under the View tab on the toolbar. Also, for that particular event, when they switched over to the new page style on stage six of the Vuelta, they forgot to fiddle with their font settings and several names got hopelessly mangled due to mis-interpretation of diacritics. You will need to repair these manually, but only for this one stage.

Anyway, highlight the results for the general classification standings. There will be about 200 lines of data. The format of the results on the Web site must be identical to that found on cyclingnews.com for major stage races, but most reporting sites follow a similar style.

Paste the highlighted text into a LibreOffice Calc spreadsheet. You can widen column B first to make room, because that column will receive most of the highlighted text. Save as stage1.ods (the Calc format). Now, importantly, because Web pages have some unwanted junk in them that may or may not be visible, DELETE the first column to the right that contains no text. It is actually full of blank spaces that will mess up the data import. Save. Now, save the file again, but his time choose CSV format (click on “All Formats” when you “Save as” to get the drop-down list of available formats). 

You will prompted to select a field delimiter. The default is a comma. Change this to a tab. The program will search for text strings separated by tabs. You can remove the quote marks from the text delimiter option and leave that blank. Go ahead and finish. Now you need to reopen the file using Calc.

When doing so, you will be presented with a dialog confirming the separator options. Make sure BOTH tabs and space are selected. No commas or anything else. Take a look now. If there is a skinny little column on the right with nothing in it DELETE THE COLUMN. It has bad invisible junk in it. Don't delete any column with text in it. For some stages this column may contain only one or two entries so be careful. Only delete the column that looks perfectly empty. (Note: when using the "No Style" view described above, this business about invisible junk may no longer be a worry.)

Again, save as a CSV file. You will be asked if you want to overwrite the file. Say yes. This step is needed to finish the file conversion. Otherwise some text strings will have spaces between them, not tabs.

Open one last time, this time with a text editor, not an Office app.

Your formatting then should look like this; notice the big clunky tab separators. If the middle section is scrunched together, separated by normal spaces, the conversion to tab separators didn't work and you'll have to try again.

||||||||||||||
|-----|---------|----------|-----|--------|-----|-----|-----|-----|-----|-------|-----|-----|
|1    |         |Edward |        | Clancy   |       |(GBr)|  	  |JLT     |     |Condor|    | 01:54|
		
You will note that some lines have a time at the end of them, others do not. Don't worry. The program knows what to do with these.

What you should look for is any blank lines at the top or bottom that got there by accident. Remove them. Also, you might have chopped off a letter or number at the beginning or end. You can fix those errors now. Save. You're done!

Copy the file stage1.csv into /tmp/races/race_name (where race_name is the name assigned earlier).

After stage1.csv is used to set up the database with rider information, it will be used to populate tables created for each stage (all done automatically by the program). Subsequent stages will thus require similar CSV files: stage2.csv, stage3.csv, and so forth. The technique for grabbing the data from Web site reports and converting to CSV format quickly becomes routine. I don't know of any way to automate this.

5. Run setup_tables.pl
Now that you have file stage1.csv stored in /tmp/races/race_name, this little program will grab everything needed to populate the base tables: riders, countries, teams. In doing so it will create a bunch of text files in the /tmp/races directory. 

A file called new_names.txt represents the first iteration of each rider name and will be used to create a “dictionary” to standardize the spelling of these names. This step needs to be taken because the spelling of names can easily change from report to report, causing problems. 

new_names.txt will be used later to (automatically) rip through all stage result files and adjust the spelling so it is uniform. If a name is misspelled or otherwise mutilated in the stage one report, it will nonetheless be used in all subsequent stages.

If everything is good, you will find a file upload.txt that contains three numbers for each entry: rider ID, country ID and team ID. If any line does not contain three numbers, there is still an error that needs to be fixed. If so, you can always re-run setup_tables.pl. Delete all the temporary text files in /tmp/races first, except for the one holding the race name. Also, delete the race table in MySQL. The command is DROP table name_of_table (i.e. 2018_Vuelta). If you don't delete the table, the  setup_tables script will fail to run because it will find a table has already been created.

This probably sounds more complicated than it is. In then end, you will have a fully populated database without having to do any tedious data entry!

In the event you get a “fix and re-run me” error, note the problem and fix it. Probably something minor like a country being expressed in ALL CAPS when it needs to be upper/lower, i.e. Swi not SWI. In any event, the nature of problem and the line number in the stage result file will be indicated.

Just delete the temporary files first before re-running, otherwise you get some errors. The only text file in /tmp/races should be race_name.txt prior to running setup_tables.pl. Likewise, delete the race table from MySQL. 

Again, in case you need to re-run setup_tables.pl, delete all text files in the /tmp/races folder except the file titled race_name.txt. Then go into MySQL and delete the table with this same race name.