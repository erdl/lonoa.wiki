# 1. What you will find here

> We found missing data in the IT database. Is this also missing in the data source?

This wiki is all about the question above. Here you will find documentation to check the original source for missing data, and then use the notebooks in this Github project to download them. 

If you want to find out if there is data in the `IT database` instead, refer to the [Github project `monitor`](http://github.com/erdl/monitor), where you will find Tableau workbooks to identify missing and outlier data. 

Because each database contains a different schema, you will need to understand how information is organized on them before storing the missing data. See the [Github project `database`](http://github.com/erdl/database) to learn about each of them and where to store the missing data.

# 2. How to check/upload data

## 2.1 Check for data in the database through NAVICAT
 1. Putty into the server
 1. Open up Navicat, and connect to ERDL
 1. Select the database you want to check (eg. DHHL, or Frog_UHM)
 1. Query search for the days you suspect you may be missing data in the readings table
 1. If data appears to be missing continue on to check the data source (eg WebCtrl, Egaurd)

## 2.2 WebCtrl

### 2.2.1 Checking data source for data

 1. Log into WebCtrl.
 1. Click on the gear symbol (if you mouse over it will say "System Configuration") in the left-hand panel. This will take you to the My settings page.
 1. In the same panel, click on the "System Settings" option.
 1. At the very top of the screen there will be a few tabs to choose from: General, Security, Communications, Scheduled Tasks, Daylight Saving, and Add-ons. Click on the "Add-ons" tab.
 1. From the "Installed" list select "Bulk Trans Server".
 1. Under the "Details" section on this page, click on the "Main page" link (this will open another tab).
 1. On the "Trend Server" page, click on "Search for trend sources".
 1. Enter the query string path in the "Search below" box, and hit search. (If you know the purpose_id of the sensor that you want to check, you can find the matching "query_string" path in the "purpose" table.)
 1. Click on the "Lookup ID" link.
 1. Input the start and end date for the time period you want to check for data, then click on "Get Trends".
 1. If the data is missing, there is no data available for that time period for that sensor. If there is data, continue on to uploading the missing data using Python scripts (to be documented at a later time)

### 2.3.2 Manual Download

Can't be done manually.

### 2.3.3 Script Download

TO-DO

## 2.3 Egauge

### 2.3.1 Checking data source for data

 1. Retrieve the Sensor name/number for the sensor that you want to check.
 1. Log into Egauge website.
 1. Mouse over "eGaurd", and select "Portfolio".
 1. Find and click on the matching sensor name/number under the Name column.
 1. A graph will pop up showing a full day's data for the selected sensor. 

### 2.3.2 Manual Download

At the top left of the graph there is an arrow pointed downward, click on the arrow and select the option, "Export data to spreadsheet (CSV)".
 1. Specify the date range you want to download data for, and choose an interval (eg 1 data point per minute) and click export.
 1. Open the CSV. If you see the data is on the CSV file then proceed to uploading the missing data to the database, if it's not on the file that means that there is no data available for that time period.

### 2.3.3 Script Download

TO-DO

## 2.4 HOBO

### 2.4.1 Checking data source for data

TO-DO

### 2.4.2 Manual Download

TO-DO

### 2.4.3 Script Download

TO-DO

# 3. Database Data Upload

## 3.1 Manually upload missing data to database:
 1. Once you have the CSV containing the missing data, you will need to reformat it to be able to upload it to the database.
 1. 
 1. 

### 3.1.1 Option 1

### 3.2.2 Option 2
