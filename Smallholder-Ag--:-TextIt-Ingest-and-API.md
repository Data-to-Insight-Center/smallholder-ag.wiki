## Smallholder Ag  : TextIt Ingest and API

TextIt service has two modules:

* **TextIt data ingestor** : Query the TextIt API and preserve TextIt data.
* **TextIt backend API** : Expose data saved in MongoDB to the Frontend services

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/textit_components.png" width="80%" height="80%" />

### TextIt data ingestor

TextIt data collector and data ingestor functionality;

* TextIt ingestor script runs at a pre-defined interval(weekly/daily). Please refer to https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/README.md for deployment guide. 
* Each time when the script runs, data collector retrieves textit data from the Textit API(https://textit.in/api/v1) and save in the file system in the hierarchy as shown in the picture below
* Once all the data is saved in the file system, data is inserted to MongoDB. 

First the raw data is saved in a MongoDB instance dedicated for the raw data. Since raw data is larger in size (which can be more that the maximum document size in MongoDB, we have used GridFS to store the raw data in MongoDB. To avoid the issue of contention with the working set of data, we have created a separate MongoDB instance (running on port 27018 ) dedicated to GridFS.

Next, the raw data is split to extract the flow, contact and run objects from the flow data, and saved in the main Mongo Instance (running on port 27017). This is the main mongo instance which the TextIt-Ingest API queries on. In addition to the flow, contact and run data, it also saves the status of data retrieval from the TextIt API. This status information can be used by the Dashboard to show server status. 
 
<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/data_ingest.png" width="90%" height="90%" />

### MongoDB database schema

<img src="https://github.com/Data-to-Insight-Center/smallholder-ag/blob/master/textit/docs/ER%20diagram.png" width="80%" height="80%" />

