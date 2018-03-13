CUT AND PASTE RESULTS FROM WEB INTO TEXT FILES

6. Repeat step 4 for for all additional stages to create files stage2.csv, stage3.csv, etc. Put a copy of each of them into /tmp/races/race_name. Don't put the originals here. You might need them again.

7. Now run fix_names.pl. This will quickly go through all your results files and correct the misspellings. There will be quite a few of them. For some reason, race results change the way they report some rider names from day to day, but since the exact spelling of the name is key to what we are doing here, it is necessary to fix this. In the event a problem occurs, the fixing will stop and you will need to start over after manually correcting the malformed name (a rare event but possible). In that case, delete all stage results in the race directory and put in fresh copies.

8. Run data_upload.pl. You will be prompted to select the event for which the above steps have been completed. The program then takes care of loading all the data from your text files – named stage1.csv, stage2.csv and so forth – into their table in the database. By now, these files will have been reformatted and otherwise manipulated several times and *.bak files created. Just ignore them.

Depending on the number of stages, this might take a while. The data entry details will scroll across the screen. 

9. Now that the Web info has been placed in a database, you can get meaningful reports. Just run compare_gc.pl. You will be prompted to select the event along with database credentials. Then just pick which stage you would like to have a report for. You can then view any or all stages. Just keep hitting 'y' for yes when prompted if you want to see more. 

10. Once the data is loaded into your database, you can delete the /tmp/races folder and all its contents. Now you are ready to add another event!
