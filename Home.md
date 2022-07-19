AIM
This project aims to simulate a real-life scenario where there is a need to build a data pipeline to prepare reusable data for Data Analysts to do rides analysis.
The solution requires a pipeline that integrates bike journey of different cities in Europe.

DESIGN
A pipeline using Microsoft Azure, Azure Dataframe Azure DataBricks, SQL DataBase and PowerBI.

Azure Data Explorer is a fast and highly scalable data exploration service for log and elementary data. Azure offers a package of services that would help complete this task efficiently.

The pipeline digests two separate datasets(csv files): one that records e-bike journeys in Europe, and another that has details of cities.The pipeline integrates these two datasets into a single SQL database.

fig: Drawing1 (1).png
End-to-End Workflow

Key pipeline stages:

Azure Data Factory (ADF)

ADF is a cloud-based data integration service that allows to integrate different data stores and perform activities on the data. ADF allows to create data-driven workflows for orchestrating and automating data movement and data transformation. Azure Data Explorer is one of the supported data stores in Azure Data Factory.

- Data Ingestion - Ingest data into Azure
   DataBase using Blobs.
   Data ingestion is the process used to load data 
   records from one or more sources into a table 
   in Azure Data Explorer. Once ingested, the 
   data becomes available for query.
   We have input folder in the BLOB to store both 
   the csv files(rides.csv and cities.csv).
   Files will always be stored in its original 
   form in the blob.
Cluster is created to execute Spark job and is assigned with 2 worker node as per the requirement(within 10GB.But, if required, depending on the size of data this can be increased. Hence a good level of scalability is ensured.

Azure DataBricks
Notebooks are created in Azure DataBricks to
facilitate the coding using PySpark. Loading
the data from the csv files stored in blob
can be retrieved and transformed.
As part of Data Preprocessing, duplication
elimination(cleaning) and adding a column Day
to include the date value exclusively from
timestamp(transformation) is performed.
Azure DevOps
Repositories are created to facilitate SQL
database server.
Service Principle is used to access values and
is secured with a password stored in Key Vault
New rides.csv file is generated every hour. Document how you want to handle the
update.???? Access tier --hot/cold
2. Visualization
PowerBI is used as the visualization tool.

SQL Database

I tried to design the SQL database like a star schema, with the rides, number_of_days, average_rides as fact tables and cities, city_details as dimension tables.
Drawing.png

Queries:
Tables:

Visualization using PowerBI

powerBI.jpg.

Test Cases
Since Spark has a few limitations to represent test cases. So I prefer to mention a few in the documentation.

Git link:
