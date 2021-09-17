## # MongodB Interview Questions

* Explain what is MongoDB ?<br />
  MongodB is object-oriented , document based NoSQL db. The data objects are stored as separate documents inside a collection.

* MongoDB Pros & Cons

  ### Pros
  Document oriented <br />
  High performance<br />
  High availability — Replication<br />
  High scalability – Sharding<br />
  Dynamic — No rigid schema.<br />
  Flexible – field addition/deletion have less or no impact on the application<br />
  Data Representation in JSON or BSON<br />
  Document-based query language that’s nearly as powerful as SQL<br />

  ### Cons
  Does not support transactions. <br />
  No ACID guarantee. <br />
  Rollbacks have to be handled by your application.<br />
  No function or stored procedure exists where you can bind the logic <br />

  MongoDb is not recommended for the highly transactional system.

* Namespace in mongodB : <br >Concatenation of collection_name & database_name

* What is sharding in MongoDB <br />
  The procedure of storing data records across multiple machines is referred as Sharding. It is a MongoDB approach to meet the demands of data growth.

* Explain what is a replica set <br /> A replica set is a group of mongo instances that host the same data set. In replica set, one node is primary, and another is secondary. From primary to the secondary node all data replicates.

* Explain what is the role of profiler in MongoDB : <br /> 
  The database profiler collects detailed information about Database Commands executed against a running mongod instance. This includes CRUD operations 
  as well as configuration and administration commands. The profiler writes all the data it collects to a system.profile collection, 
  The slowms field indicates operation time threshold, in milliseconds, beyond which operations are considered slow.

* Journaling : <br />
  MongoDB writes the in-memory changes first to the on-disk journal files. If MongoDB should terminate or encounter an error before committing the 
  changes to the data files, MongoDB can use the journal files to apply the write operation to the data files.

* What are Databases in MongoDB : admin, local, config

* What is the Mongo Shell : JS Shell hat allows interaction with a MongoDB instance from the command line. With that one can perform administrative 
  functions, inspecting an instance, or exploring MongoDB. 

* Index type : 
  * single field index
  * compound indexses
  * multikey index
  * Geospatial Index
  * Text Indexes
  * Hashed Indexes
  
* Aggreagation
  Aggregation operations group values from multiple documents together, and can perform a variety of operations on the grouped data to return a single 
  result
  1. Aggreagate Pipeline
  MongoDB’s aggregation pipeline is a framework to perform a series of data transformations on a dataset. The first stage takes the entire collection of 
  documents as input, and from then on each subsequent stage takes the previous transformation’s result set as input and produces some transformed 
  output.
  geoNear, group, match, sort, skip, limit, unwind, out : (takes all the documents returned from previous stage and writes them to a collection)

  2. Map Reduce.

* allowDiskUse : When set to true, aggregation stages can write data to the _tmp subdirectory in the dbPath directory.

