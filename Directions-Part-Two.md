CUT AND PASTE RESULTS FROM WEB INTO TEXT FILES

6. Repeat step 4 for for all additional stages to create files stage2.csv, stage3.csv, etc. Put a copy of each of them into /tmp/races/race_name. Don't put the originals here. You might need them again. You can add as many new reports as you like, or if you are updating daily, one at a time.

If you find the /tmp/races folder has gone missing, just run .data_upload and it will get re-created. You need to then copy all your stageX.csv files into it again.

7. Run data_upload.pl. You will be prompted to select the event for which the above steps have been completed. The program then takes care of loading all the data from your text files – named stage1.csv, stage2.csv and so forth – into results fields in the database. No matter how many report files you have, only new ones not yet dealt with will be processed. One of the steps has to do with fixing the many instances of badly expressed names. For some reason, most Web sources for results make spelling errors or otherwise mangle rider names from day to day. These need to be uniform in all instances for the program to work, so errors are fixed prior to uploading. You will see a bunch of *.bak files in your races folder as a consequence. You can simply ignore them. 

Depending on the number of stages, this might take a while. The data entry details will scroll across the screen. 

If you are adding only one or two reports, as would be the case for an ongoing event, just add those files to the race folder along with the previous ones. The folder should contain a copy of every stage report accumulated so far.

Again, if you come back and find the race results folder is gone, just run data_upload.pl and it will re-create the folder for you. Remember to copy all your stage result reports--stage1.csv, stage2.csv, etc.--into it. Then re-run data_upload.pl. The first time you run it, it will stop after creating the folder. The second time you run it, it will see the folder is available and start processing the files that need processing, ignoring the old ones.

9. Now that the Web info has been placed in a database, you can get meaningful reports. Just run compare_gc.pl. You will be prompted to select the event along with database credentials. Then just pick which stage you would like to have a report for. You can then view any or all stages. Just keep hitting 'y' for yes when prompted if you want to see more. 

10. Once the data is loaded into your database, you can delete the /tmp/races folder and all its contents. Now you are ready to add another event!
