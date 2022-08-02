# AIM
This project aims to simulate a real-life scenario where there is a need to build a data pipeline to prepare reusable data for Data Analysts to do rides analysis.
The solution requires a pipeline that integrates bike journey of different cities in Europe.

# DESIGN
A pipeline using Microsoft Azure, Azure DataFactory, Azure DataBricks, SQL DataBase and PowerBI.

Azure is a fast and highly scalable data exploration service for log and elementary data. Azure offers a package of services that would help complete this task efficiently.

The pipeline digests two separate datasets(csv files): one that records e-bike journeys in Europe, and another that has details of cities.The pipeline integrates these two datasets into a single SQL database.


<img width="1431" alt="Drawing Architecture" src="https://user-images.githubusercontent.com/64665738/179803834-d508e5c8-6a92-4dd4-8c75-27f377ff302c.png">

<img width="1431" alt="Drawing Architecture (1)" src="https://user-images.githubusercontent.com/64665738/182387826-85bdd43e-6588-4ea5-9c73-5d5c0a26a716.png">
# Key pipeline stages:
1. ## Azure Data Factory (ADF)

ADF is a cloud-based data integration service that allows to integrate different data stores and perform activities on the data. ADF allows to create data-driven workflows for orchestrating and automating data movement and data transformation. 
> **Data Ingestion** - 

Cluster is created to execute Spark job and is assigned with 2 worker node as we have choose the minimal(within 10GB).But, if required, depending on the size of data this can be increased. Hence a good level of scalability is ensured.

>**Azure DataBricks**

Ingest data into Azure SQL Database using Blobs. Data ingestion is the process used to load data records from one or more sources into a table in Azure . Once ingested, the data becomes available for query.We have input folder in the BLOB to store both the csv files(rides.csv and cities.csv).Files will always be stored in its original form in the blob.

Notebooks are created in Azure DataBricks to facilitate the coding using PySpark. Loading the data from the csv files stored in blob
can be retrieved and transformed. As part of Data Preprocessing, elimination of duplicates(cleaning) and adding a column 'Day' to include the date value exclusively from timestamp(transformation) is performed.

Pipeline is created to deploy notebooks in DataBricks.

Repositories are created to facilitate SQL database server.Service Principle is used to access values and is secured with a password stored in Key Vault.We use SQL database server to process the queries and generate output. 

When new rides.csv file is generated every hour, we add triggers in the pipeline created in ADF. Using the triggers we can schedule to receive the files.

# Azure SQL Database

I tried to design the SQL database like a star schema, with the rides, number_of_days, average_rides as fact tables and cities, city_details as dimension tables.


<img width="1346" alt="Drawing SQL" src="https://user-images.githubusercontent.com/64665738/179803969-6b760b94-c8cf-452e-b606-0f199a74edb3.png">

2. ## Visualization

PowerBI is used as the visualization tool.Power BI is a cloud-based tool that integrates seamlessly with applications and dashboards are created .

![powerBI](https://user-images.githubusercontent.com/64665738/179700184-bc950623-8059-4120-a720-54d3dc3e61a6.jpg)


# Test Cases

> TestCase1 : Validate no duplicates in resultant file.
> TestCase2 : Validate input file is still available and not altered after process is completed or terminated.
> TestCase3 : Validate PowerBI report matches query result.
> TestCase4 : Select a sample from input file and verify its presence in the output file.

