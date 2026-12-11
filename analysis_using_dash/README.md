# Analysis using Plotly Dash

![Project Header](../others/images/Plotly_Stock_Analysis_Dashboard.png)

## Table of Contents
- [Project Dscription](#project-description)
- [Dataset](#dataset)
- [Requirements](#Requirements)
- [Folder/File Description](#folder-file-description)
- [Result summary](#Result-summary)
- [Licensing, Authors, Acknowledgements](#Licensing-Authors-Acknowledgements)

### Project Description

This is part three of the object where Ploty dashboard is created using object oriented design princicples in python. The user can analyse the financial statements of the top 100 listed companies in the US. This dashboard puts the power in the hands of the user to click through the different elements of the dashboard and make an informed decision about various stocks, compare different stocks or compare different entities of a single stock.
More about the project is available here on medium [Using design patterns to create Plotly Dashboard](https://medium.com/@kumar.byes/using-design-patterns-to-create-plotly-dashboard-82659d82b5af) 

### Dataset

Data used in the project is obtained from alpha vantage api. After querying the endpoints, a local postgres database is created. More about data collection I have explained here in the [Automating Fundamental Analysis: Building a PostgreSQL Pipeline with SQLAlchemy](https://medium.com/me/stats/post/ecec12a8966f). If run locally, it uses postgres database. If run on python anywhere, it uses CSV files. 

### Requirements

[Requirements](requirements_dash.txt)


### Folder/File Description

The following folders exist at the moment:
1. **dash_utility**: dash elementts packed as classes exist here
2. **plot_utility**: pltly graph elements packed as classes exist here
3. **statement_utility**: financial statements as classes exist here
4. **dash_app.py**: used for hosting the website on pythonanywhere.com
4. **dash_app_local.ipynb**: used to run locally on jupyter notebook

### Result Summary

A nice Plotly dashboard is available here...

[Dashboard](https://srikrishnanb.pythonanywhere.com/)

### Licensing

[License](../LICENSE.txt)