Welcome to the Bicycle_Stage_Race_Results_Viewer wiki!

Followers of professional bicycle racing view sites such as cyclingnews.com to find daily reports on famous stage races like the Giro de Italia and Tour de France. Published results include the finishing position and times of all the riders. A separate list shows the general classification, which aggregates day-to-day results to determine the winner of the overall event.  

Considering there are close to 200 competitors in these events, there's a lot of information. But wouldn't it be interesting to see, in addition, a number for each racer showing the relative change in position on the general classification each day? Such a number would give a quick sense of the rider's movement up or down compared to their fellow racers. Thus rider A, in addition to being reported in, say 31st place on day number four of a 21-day stage race, would also be reported as having moved up nine places from the day before when they had ranked 40th.  

A positive number would show movement forward, a negative number movement backward, and a zero would represent no change in a competitor's standing. 

It turns out, it's possible to do this using a few simple tools (provided here). Three are used to set up the results for viewing. A fourth handles data entry and is run whenever new information is available. Finally, compare_gc displays results for any event that has been created.

create_three_tables.pl

create_results_folder.pl

setup_tables.pl

data_upload.pl

compare_gc.pl

The trick is to capture the information from daily report in such a way that it can be added to a database. Once captured, the data can be queried and displayed as desired. 

Be advised: while the directions to implement this stuff may seem somewhat complicated at first, it quickly becomes apparent that it is in fact very simple and easy to use.

Version Factoids

Version 4.0 (the latest and only one included here) allows the user to add stage results one day at a a time and see the results as they unfold in real time. Version 3.0 had some problems with the character set and diacritics that appeared overnight making the code not work properly. Version 2.0 expected the user to wait until all stages were completed so all result files would be available for processing at the same time, thus limiting the view to a historical review of a completed event. Version 3.0 corrected some errors. Version 4.0 corrected some more minor errors.
