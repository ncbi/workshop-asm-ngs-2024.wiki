# Step 1: Go to <https://console.cloud.google.com> and log into your account using the google account email address you provided to us.

You may have to click through some EULA text.

# Step 2: Go to the BigQuery SQL Workspace

![Find BigQuery workspace](bigquery_bigquery.png "Search for BigQuery"
)
Click the search bar in the top middle of the screen and enter __BigQuery__ as the search term and click on the
BigQuery search result.

# Step 3: Add `ncbi-pathogen-detect` to the Data Explorer  

Adding the project `ncbi-pathogen-detect` to the Data Explorer makes it much
more convenient to get started with the dataset.  Click the __+ ADD__ button
on the left side of the screen, in the Explorer panel.
Next, select __Star a project by name__ and paste __ncbi-pathogen-detect__ into
the Pin a project box and click __STAR__.

### 1. Click __+ Add__ 
![Click Add](bigquery_data_explorer.png)

### 2. Click __Star a project by name__
![Click Star a project by name](add_data.png)

### 3. Enter ncbi-pathogen-detect into the __Star a project__ box and click __STAR__
![Enter ncbi-pathogen-detect](star_a_project.png)

# Step 4: Take a look at the tables available in the pdbrowser dataset

You can get to a view of the structure of a table by clicking on the tables in t
he Data Explorer, for example `ncbi-pathogen-detect.pdbrowser.microbigge`.
![Use the Data Explorer to get information about the BigQuery table](bigquery_view_details.png "Click triangles to expand and select microbigge table"
)<br/>
Click the Triangles (<span style="color:red">1</span>) to expand and show the co
llection. Click the microbigge table (<span style="color:red">2</span>) to view
information about that table.

Within the table information panel you can click __SCHEMA__ to list the fields a
nd __PREVIEW__ to show some sample data from the table.

# Step 5: Run an example query 

Click the __*Untitled query__ tab and enter the following query, notice that the table `` `ncbi-pathogen-detect.pdbrowser.microbigge` `` is enclosed in backticks (the character under the ~ on the keyboard), then press __Run__ to run the query and get the results.

```SQL
select count(distinct(biosample_acc)) from `ncbi-pathogen-detect.pdbrowser.microbigge`
```

![Enter the query and press Run](bigquery_example_first_query.png "Don't forget to press Run")

# For more information on using BigQuery and SQL see our [Useful links page](4.-Some-Useful-Links)
