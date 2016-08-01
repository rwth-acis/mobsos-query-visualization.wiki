# MobSOS Query Visualization - Tutorial

In this short tutorial we describe how to get started with MobSOS QV.
In particular, you learn how to add your own data sets, author persistent
parametric query visualizations, and make use of multiple visualizations
to create dashboards. For this tutorial, we provide a demo deployment of
the service without the need to install it yourself. The only prerequisites
for this tutorial are basic knowledge of SQL and a modern Web browser.

### 1. Get Started

MobSOS QV requires authentication with OpenID Connect. For our demo deployment
you can use the OpenID Connect server provided by the Learning Layers project.
Before we start you will need to create an account, unless you already have one.

1. Open your browser and create an account at https://api.learning-layers.eu/account.
2. Go to https://api.learning-layers.eu/mobsos-qv.
3. Authenticate with your account credentials.
4. Grant MobSOS QV access to your user data.

Welcome to the MobSOS QV authoring environment!

### 2. Adding a Database

Per default, any MobSOS QV account initially includes a data set `example` for testing purposes. 
In this section you will learn how to explore this data set and author your first query visualization. 
First, we'll get an overview of this data set in tabular form. 

To work with other data, you can add databases. To do this, click on "Manage Databases" and fill in the database credentials. The Database Key you choose will be the name for this database connection in the interface. Click Add Database and return to the main screen.
In the same view you can also delete database connections you no longer need.

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_db_add.gif"/>
</p>

### 3. Getting an Overview of a Data Set

In this section you will learn how to explore this data set and author your first query visualization.
First, we'll get an overview of this data set in tabular form.
Notice, that per default, we use the visualization type _Google Table_ pre-selected in the `Visualization Type` dropdown.
This is the most generic visualization type which is applicable to any query result.

1. Enter `show tables` in the _Query Statement_ field.
2. Click the _Visualize_ button.
3. Check the tables that appeared in the _Visualization_/_Preview_ tab.

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_showtables.gif"/>
</p>

Once you know which tables are available, you can explore their particular attributes.
The following steps illustrate this on the example of table `payments`.

1. Enter `describe payments` in the _Query Statement_ field.
2. Click the _Visualize_ button.
3. Check the list of attributes shown in the _Visualization_ tab.

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_describeP.gif"/>
</p>

__IMPORTANT__:Notice that the `show tables` and `describe <table>` statements are specific for MySQL.
However, other supported DBMS like IBM DB2, Oracle DB or Derby provide own statements for the same purpose.

### 4. Saving Queries and Exporting a Visualization

There are two ways to save a query you visualized for later use. The first one is to just press the save button that will be enabled when a query was successfully visualized. The second way is to export the query as HTML or as widget. If you do this, the query will be automatically saved. Note that when you save a Query, the title you entered for the Query will be used to identify it. If you did not enter a title, a number will be chosen as title.

To keep have the information you see in the _Visualization_ tab always available visualizations can be exported. To do this, switch from the _Preview_ tab to the _HTML_ tab. You can now either copy the HTML code from the textarea into a website of your own, or just click the _Save_ button, to download the exported visualization as an HTML file.

When you've done this, open the exported visualization in another tab to have the overview over the data always available. If you like, you can do this with multiple `describe` call and paste the exported code in one HTML file to have all overviews available in one place.

If you later want to remove a query you created, you can do this with the _Manage Queries_ Link at the top of the page.

### 5. Authoring a Query Visualization

With an overview of available tables and attributes, it's now time to author your first simple query visualization.
We will now use the two attributes `customerNumber` and `amount` of table `payments` for your first simple query visualization. In particular, we want to visualize the top-ten customers in terms of total payments as a bar chart and 
save this visualization for later use.

1. Enter the title `Top-10 Customers` for our query visualization in the _Query Title_ field. 
2. Enter the following SQL statement in the _Query Statement_ field.
```sql
select customerNumber as "Customer", sum(amount) as "Total Payments" from payments group by customerNumber order by sum(amount) desc limit 10
```
3. Select visualization type `Google Bar Chart` from the _Visualization Type_ dropdown. 
4. Click the _Visualize_ button

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_top10.gif"/>
</p>

Congratulations! You authored your first query visualization. Now inspect the result in the _Visualization_ tab. You can later return to this query visualization by selecting it from the _Stored Queries_ dropdown at the very top of the user interface.

To see which kind of data is compatible with which visualizations you can click the _Help_ link at the top and look at the section "(6) Selecting an Output Format". In general the _Google Table_ can display any result, while all other types require all but the first column to be numbers. Additionally the _Timeline Chart_ requires the first column to be a date and the _Pie Chart_ can't handle results with more than 2 columns.

### 6. Authoring Parameterized Queries with Filters

In the next step you author a more sophisticated parametrized query introducing the filter concept in MobSOS QV.
At the same time, you'll learn how to visualize metrics in timelines.

First we will create a filter from the query we just used.
Filters always consist of a single column that can contain any type of data.
in our case we want to turn the `user_id` field into a filter.

1. Clear the _Query Title_ field to not accidentially overwrite our query.
2. Change the query to only return the users ids:
```sql
SELECT distinct customerNumber as "Customer" FROM payments;
```
3. Change the visualization type back to table
4. Click the _Visualize_ button

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_filter1.gif"/>
</p>

You should now have a table with all user ids in the _Preview_ tab.
Now we are going to turn this query into a filter.

1. Give the query a title that describes the values. For this simple filter just use `Customers`
2. Click on the "Convert to filter" button
3. You should be on the filter managemant screen now with all data from the query already filled in.
4. Click on _Add Filter_ to add the filter

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_filter2.gif"/>
</p>

In the same view you can also delete filters you no longer need.
Now go back to the main view and expand the _+Filter_ section.
You should now have a `user_id` filter with all values of user ids in a dropdown menu.

We can now use that filter in query by surrounding the name of the filter in a pair of $.
Try this out with the following Query:
1. Set the Query title to `Orders of user`
2. Use this query:
```sql
SELECT * FROM classicmodels.orders WHERE customerNumber = $Customers$;
```
3. Select a user id in the filter dropdown menu.
4. Click the _Visualize_ button

<p align="center">
  <img src="http://dbis.rwth-aachen.de/las2peer/qv-service/images/qv_filter3.gif"/>
</p>

You now know how to author Visualizations with the Query Visualization Service!

