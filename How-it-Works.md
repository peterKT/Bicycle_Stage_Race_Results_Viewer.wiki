In a nutshell, what we will be doing here is copy and paste the GC info into a spreadsheet. Then converting the spreadsheet into a comma-separated-value text file which is used to populate a database. Once the database is ready, a small command-line program queries the database and displays the results in a terminal window. 

It's actually pretty neat. Instead of seeing results like this:

|Pos  |Name                                   | Country|Team               |Time   |
|-----|:--------------------------------------|:-------|:------------------|:---------|

1.|Christopher Froome  |(GBr)  |Team Sky:	       |38:26:28
2. Fabio Aru (Ita) Astana Pro Team		0:00:18
3. Romain Bardet (Fra) AG2R La Mondiale	        0:00:51
4. Rigoberto Uran (Col) Cannondale-Drapac	0:00:55
5. Jakob Fuglsang (Den) Astana Pro Team	0:01:37

You will see something like this (but nicer looking):


Name                          Country  Team                             Place   Time  Prev   Change    
1. Christopher Froome		(Gbr)	   TeamSky			1 	38:26:28	1	  0
2. 
3. 
4. 
5. 
Name				Country Team			 	Place 	Time 		Prev Change

Fabio Aru			(Ita)	   AstanaProTeam		2 	38:26:46	3	+1
Romain Bardet		(Fra)	   AG2RLaMondiale		3 	38:27:19	7	+4
Rigoberto Uran		(Col)	   Cannondale-Drapac		4 	38:27:23	11	+7
Jakob Fuglsang		(Den)	   AstanaProTeam		5 	38:28:05	15      +10
Daniel Martin			(Irl)	   Etixx-Quick-Step		6 	38:28:12	4	 -2
Simon Yates			(GBr)	   Orica-Scott			7 	38:28:30	6	 -1

Note the addition of information showing how today's position compares to yesterday's.

You will also get an option to display the results sorted according to relative movement, i.e. with the riders moving up the most at the top. Numbers with a plus will be highlighted in green on your screen and negative numbers in red. 

This is all designed for anyone running a Linux distribution and the tools are run in a terminal window, where the results are also displayed. You need to have Perl installed along with MySQL and LibreOffice. Plus the five little command-line helper programs that should be downloaded (they don't install; they just run). 

I would suggest placing them together in their own folder.  Make sure they are executable, i.e. chmod 766 filename.pl. Also, make sure MySQL can SELECT INTO OUTFILE using the /tmp directory for its output. Sometimes its settings need to be fiddled with to get it to do that.
