## Smallholder Ag  : TextIt Ingest and API

TextIt service has two modules:

* **TextIt data ingestor** : Query the TextIt API and preserve TextIt data.
* **TextIt backend API** : Expose data saved in MongoDB to the Frontend services

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/textit_components.png" width="80%" height="80%" />

### TextIt data ingestor

TextIt data collector and data ingestor functionality;

* TextIt ingestor script runs at a pre-defined interval(weekly/daily). Please refer to https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/README.md for deployment guide. 
* Each time when the script runs, data collector retrieves textit data from the Textit API(https://textit.in/api/v2) and save in the file system in the hierarchy as shown in the picture below
* Once all the data is saved in the file system, data is inserted to MongoDB. 

First the raw data is saved in a MongoDB instance dedicated for the raw data. Since raw data is larger in size (which can be more that the maximum document size in MongoDB, we have used GridFS to store the raw data in MongoDB. To avoid the issue of contention with the working set of data, we have created a separate MongoDB instance (running on port 27018 ) dedicated to GridFS.

Next, the raw data is split to extract the flow, contact and run objects from the flow data, and saved in the main Mongo Instance (running on port 27017). This is the main mongo instance which the TextIt-Ingest API queries on. In addition to the flow, contact and run data, it also saves the status of data retrieval from the TextIt API. This status information can be used by the Dashboard to show server status. 
 
<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/data_ingest.png" width="90%" height="90%" />

### Current Smallholder-ag Database Design

Currently we have 3 databases:
* Raw database: for Zambia and Kenya
* Split database: for Zambia and Kenya
* Integrated database: for Zambia and Kenya

Split database has 3 main collections, flows, runs and contacts.

The new database would be the “Integrated” database that would consist of data analyzed and integrated from the split database. Below image shows the design of the current database.

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/db_design.png" width="80%" height="80%" />



Currently we are clear on one requirement;
* Need to have responses received by the farmers analyzed across the flows for a given period of time. 
Below image shows the structure of the data needed.

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/question_responses.png" width="80%" height="80%" />


For each requirement, or for a combination of requirements, we can create a collection in the ‘Integrated’ database. 

For the first requirement we can create the collection, ‘contact_responses’, in the ‘Integrated’ database. The schema of this collection would be as follows;

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/schema.png" width="40%" height="40%" />




<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/schema_example.png" width="75%" height="75%" />



For this analysis we need to consider the followings;
* Need to know the unique labels and should make sure than labels have unique questions. 
* Need to ignore the test flows for the analysis. 
* Need to know exactly when and what time the runs are released to the farmers. For Zambia we know its Monday at 11am(GMT)
* Should ignore the responses comes after 1 week time???
* Need to distinguish the non-responded vs. unasked questions. As in the example [] would be non-responded questions and ‘-‘ would be unasked questions.

### Auto populate additional flow and contact metadata

I have created a script that can add additional metadata to flows and contacts.  This scripts pulls information from Split database and add the additional values to flows and contacts in the Split database itself. 

Following image contained the metadata added to flows and contacts;


<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/metadata.png" width="40%" height="40%" />




Last Responded Date in Contacts metadata is used to display the non-responsive contacts in the Web UI.


### Export Flow metadata from Excel Spreadsheet

* A script has been created to extract flow metadata from an Excel sheet and update the additional metadata in the Split database.

### Improvement to Backend REST API

Recently many features are added to the backend such as, the Processed database, additional metadata in flows and contacts, etc. In order to move the data generated with these new functions, we created new API functionalities in the Backend REST API. We have also improved some of the previous methods to provide the additional metadata added in the backend. 

### Maintenance and Monitoring

* MongoDB databases in test and production environments are populated with all the historical TextIt data. 

* SOIC is monitoring the test and production servers and the tomcat instances deployed in the two environments. If they encounter any issues with the servers or the tomcat instances, an automated notification is sent to developers. 

* We have deployed a script in test and production environments to check whether MongoDB instance are up and running. It checks the status daily and if there is any issue with the database, the script sends an automatic notification to developer. 


### MongoDB database schema

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/ER%20diagram.png" width="80%" height="80%" />

