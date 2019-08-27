Sections
- Initial setup
- Permissions
- Adding new sensors
- Database tables
- Troubleshooting

# Initial setup
In order to set up a new lonoa project see the readme https://github.com/erdl/lonoa/blob/master/README.md

# Permissions
### File permissions
1) lonoa
    - Running a lonoa project requires the lonoa user to have read, write, and execute file permissions on that project's folder.
    - Run the command ```su lonoa``` on the server before running setup scripts like init_database.py, because it substitutes in the lonoa user, ensuring that those setup scripts create the project with the proper file permissions.
2) general users
    - in order to upload hobo csv's, general users will need a way to move csv files into the folder ```<lonoa project name>/hobo/script/to-insert/``` which can be done 2 main ways
        - method 1 upload the file to a directory they can write to and copy the folder after running ```su lonoa```
        - method 2 obtain read/write permissions on the folder ```<lonoa project name>/hobo/script/to-insert/```

### Database permissions

1) lonoa user - needs create database permissions
   - ```psql -c 'CREATE USER lonoa WITH CREATEDB;' <database name>```
2) general users - can add them to lonoa postgres database group, so they can access the database
    - ```psql -c 'ALTER GROUP lonoa ADD USER <username>;' <database name>```

# Adding new sensors (with existing script_folders)

Add new sensors to the sensor_info table, in order to start acquiring their readings.

### egauge
in order to run api_egauge.py, egauge rows in sensor_info need these columns to be filled
- purpose_id
- query_string - first part of egauge api url; (e.g. ```egaugeX``` in ```http://egaugeX.egaug.es/```)
- script_folder - ```egauge```
- unit - e.g. ```kW```, ```F```, ```RH```, etc.
- data_sensor_info_mapping - column name in egauge reading csv obtained from api; e.g. ```Usage [kW]```
- is_active - True
- last_updated_datetime - datetime 1 minute before the first reading you want to obtain

### webctrl
in order to run api_webctrl.py, webctrl rows in sensor_info need these columns to be filled to run 
- purpose_id
- query_string
- script_folder - ```webctrl```
- unit - e.g. ```kW```, ```F```, ```RH```, etc.
- is_active - True
- last_updated_datetime - datetime 1 minute before the first reading you want to obtain

### hobo
in order to run extract_hobo.py, hobo rows in sensor_info need these columns to be filled to run 
- purpose_id
- query_string - value after plot title in hobo csv (e.g. ```9790163``` in  ```"Plot Title: 9790163"```)
- script_folder - ```hobo```
- unit - e.g. ```kW```, ```F```, ```RH```, etc.
- is_active - True
You will need a row in sensor_info for each unit column in the hobo csv (which usually has 3 columns), in order for any of its readings to be inserted.

# Database tables
TODO

# Troubleshooting
TODO