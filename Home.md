Welcome to the sensors wiki!


CHECK/UPLOAD DATA:

Check for data in the database through NAVICAT=
1)Putty into the server
2)Open up Navicat, and connect to ERDL
3)Select the database you want to check (eg. DHHL, or Frog_UHM)
4)Query search for the days you suspect you may be missing data in the readings table
5)If data appears to be missing continue on to check the data source (eg Webcontrol, Egaurd)

Checking data source for data-Webcontrol:
1)Log into Webcontrol.
2)Click on the gear symbol (if you mouse over it will say "System Configuration") in the left-hand panel. This will take you to the My settings page.
3)In the same panel, click on the "System Settings" option.
4)At the very top of the screen there will be a few tabs to choose from: General, Security, Communications, Scheduled Tasks, Daylight Saving, and Add-ons. Click on the "Add-ons" tab.
5)From the "Installed" list select "Bulk Trans Server".
6)Under the "Details" section on this page, click on the "Main page" link (this will open another tab).
7)On the "Trend Server" page, click on "Search for trend sources".
8)Enter the query string path in the "Search below" box, and hit search. (If you know the purpose_id of the sensor that you want to check, you can find the matching "query_string" path in the "purpose" table.)
9)Click on the "Lookup ID" link.
10)Input the start and end date for the time period you want to check for data, then click on "Get Trends".
11)If the data is missing, there is no data available for that time period for that sensor. If there is data, continue on to uploading the missing data using Python scripts (to be documented at a later time)



Checking data source for data-Egaurd (egauges):
1)Retrieve the Sensor name/number for the sensor that you want to check.
2)Log into Egauge website.
3)Mouse over "eGaurd", and select "Portfolio".
4)Find and click on the matching sensor name/number under the Name column.
5)A graph will pop up showing a full day's data for the selected sensor. At the top left of the graph there is an arrow pointed downward, click on the arrow and select the option, "Export data to spreadsheet (CSV)".
6)Specify the date range you want to download data for, and choose an interval (eg 1 data point per minute) and click export.
7)Open the CSV. If you see the data is on the CSV file then proceed to uploading the missing data to the database, if it's not on the file that means that there is no data available for that time period.

Manually upload missing data to database:
1)Once you have the CSV containing the missing data, you will need to reformat it to be able to upload it to the database.
2)
3)
Option 1:

Option 2:
