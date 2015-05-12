# MobSOS Query Visualization - Tutorial

In this short tutorial we describe how to get started with MobSOS QV.
In particular, you learn how to add your own data sets, author persistent
parametric query visualizations, and make use of multiple visualizations
to create dashboards. For this tutorial, we provide a demo deployment of
the service without the need to install it yourself. The only prerequisites
for this tutorial are basic knowledge of SQL and a modern Web browser.

### Get Started

MobSOS QV requires authentication with OpenID Connect. For our demo deployment
you can use the OpenID Connect server provided by the Learning Layers project.
Before we start you will need to create an account, unless you already have one.

1. Open your browser and create an account at https://api.learning-layers.eu/account.
2. Go to https://api.learning-layers.eu/mobsos-qv.
3. Authenticate with your account credentials.
4. Grant MobSOS QV access to your user data.

Welcome to the MobSOS QV authoring environment!

### Getting an Overview of a Data Set

Per default, any MobSOS QV account initially includes a data set `example` for testing purposes. 
In this section you will learn how to explore this data set and author your first query visualization. 
First, we'll get an overview of this data set in tabular form. 
Notice, that per default, we use the visualization type _Google Table_ pre-selected in the `Visualization Type` dropdown.
(TODO: create issue "rename output format to visualization type")
This is the most generic visualization type which is applicable to any query result.

1. Enter `show tables` in the _Query Statement_ field.
2. Click the _Visualize_ button.
3. Check the list of tables shown in the _Visualization_ tab.

Once you know which tables are available, you can explore their particular attributes. 
The following steps illustrate this on the example of table `payments`. 

1. Enter `describe payments` in the _Query Statement_ field.
2. Click the _Visualize_ button.
3. Check the list of attributes shown in the _Visualization_ tab.

__IMPORTANT__:Notice that the `show tables` and `describe <table>` statements are specific for MySQL.
However, other supported DBMS like IBM DB2, Oracle DB or Derby provide own statements for the same purpose.

### Authoring a Query Visualization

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

Congratulations! You authored your first query visualization. Now inspect the result in the _Visualization_ tab. You can later return to this query visualization by selecting it from the _Stored Queries_ dropdown at the very top of the user interface.

### Authoring Parameterized Queries with Filters

In the next step you author a more sophisticated parametrized query introducing the filter concept in MobSOS QV.
At the same time, you'll learn how to visualize metrics in timelines.

TODO: complete section (Use pre-defined filter "Customers" and do something with it)

### Managing Databases, Queries & Filters
TODO: write further sections
* Add/remove own database
* Add/remove own queries
* Add/remove own filters

### Exporting Query Visualizations
TODO: write further sections
* Creating a Widget Dashboard
* Instrumenting Web Sites with Visualizations

## What do you think?

Thanks for using MobSOS QV! Only with your help we can improve MobSOS QV in future. 
There are several ways for you to help us:

* Participate in our survey (MobSOS Surveys)
TODO: setup survey for MobSOS QV; select instrument (DR)
* Share your feature ideas (Requirements Bazaar)
TODO: link to ReqBaz? Seems to not work currently. Issue filed.

