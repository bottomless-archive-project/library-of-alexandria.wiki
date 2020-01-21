### Administrator Application

This application's goal is to provide basic database administrator tasks (initialize the databases, query statistics, initiate the re-crawling of failed tasks etc).

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.data.mongodb.host**             | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**             | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**         | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**         | The password to access the database named `loa` on the MongoDB database server. |
| **loa.indexer.database.host**            | The host of the Elasticsearch database. |
| **loa.indexer.database.port**            | The port of the Elasticsearch database. |

