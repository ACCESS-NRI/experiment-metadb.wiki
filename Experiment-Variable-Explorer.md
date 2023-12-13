Create plots of when the variables of an experiment are present in the timeline of the experiment.
# Script
`generate_variable_timeseries.py` generates the list of groups of variables that appears together in the same time period for a given experiment and output a json.
```
python3 gererate_variable_timeseries.py experiment_name coordinate_variable_file output_filename
```
where coordinate_variable_file is a json file which contains list of coordinate variables for each realm and experiment_name is the name of a experiment present in intake catalog.

# Web App
The json generated from the script is plotted on a web app using react.js and next.js. The app is hosted on vercel. The page is available under the "catelog" folder in src/app.
