*** all information taken from class reading***

# Javascript Data Modeling:

Data modeling in Javascript is the process of taking a real world or conceptual idea and encoding it into Javascript’s built in data types.

### It is important to follow several practices to boost software readability and maintainability. 
* **Boolean** _values should be used when the data can have only two states. _
* **Numbers** _should be used when the data could support arithmetic operations._
* **Strings** _should be used when the data is representing a natural language._
* **Arrays** _should be used to bundle multiple pieces of like data._
* **Objects** _should be used to bundle multiple pieces of different data._

# Modeling behaviors
### CRUD - Basic Data Operations
* **CREATE** - Add a record to a data store
* **READ** - Retrieve a record from a data store
* **UPDATE** - Update a record within a data store
* **DELETE** - Remove a record from a data store

# NoSQL Databases:
A “NoSQL” database is based on document storage. [not on a table format]
A Document database puts all of that information into One Record that you can retrieve very quickly, having all of the data you want at your disposal.Typically, Document data is keyed by an ID, so it acts like an Object, letting you find records in O(1) time. Documents are not structure. They are pure JSON, storing and retrieving any data that you put into your JSON objects. This makes them Flexible, but unstructured, hence the name.

### Document databases are great for “Read-Heavy” usage and frequent aggregations.

When modeling data for a Document, it’s best to start with considering the data you NEED, not the data that’s available. In other words, work backwards. 