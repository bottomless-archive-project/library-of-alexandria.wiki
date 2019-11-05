
The Library of Alexandria project consists of more than one (usually) scalable applications. Not all of them are mandatory for the archiving effort. Some of them are created for administrating or maintenance purposes.

### Administrator Application

This application's goal is to provide basic database administrator tasks (query statistics, initiate the re-crawling of failed tasks etc).

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **loa.database.host**                    | The host location of the MongoDB database server. *(Default value: localhost)* |
| **loa.database.port**                    | The port open for the MongoDB database server. *(Default value: 27017)* |
| **loa.database.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **loa.database.password**                | The password to access the database named `loa` on the MongoDB database server. |
| **loa.indexer.database.host**            | The host of the indexer application. |
| **loa.indexer.database.port**            | The port of the indexer application. |

### Vault Application

Responsible for storing documents on the filesystem and making them available via a web endpoint.

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **loa.vault.location.type**              | Describes the type of the vault's location. Could be either `file` or `smb`. When it's set to `file` then the vault will be located on the local filesystem. When it's set to `smb` then it will be located somewhere on the network. For more information check [here](https://en.wikipedia.org/wiki/Server_Message_Block). *(Default value: file)* |
| **loa.vault.location.file.path**         | Used only when `loa.vault.location.type` is set to `file`. Path to the location of the vault on the filesystem. |
| **spring.data.mongodb.host**                    | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**                    | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**                | The password to access the database named `loa` on the MongoDB database server. |
| **loa.compression.algorithm**            | This property describes what compression algorithm should be used while saving documents to the vault. The available values are `lzma`, `gzip`, `none`. [LZMA](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Markov_chain_algorithm) have the best compression ratios while being quite CPU resource-intensive, [GZIP](https://en.wikipedia.org/wiki/Gzip) is better than no compression but a little bit worse than LZMA while having minimal CPU footprint while `none` is saving the documents without compression. *(Default value: none)* |

### Queue Application

This application's goal is to provide an abstraction layer between the downloaders and the generators.

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.artemis.embedded.persistent** | Should the queue persist its contents to the filesystem. If it's set to true and the parameter `spring.artemis.embedded.data-directory` is configured, then the contents of the queue will be persisted between runs. *(Default value: true)* |
| **spring.artemis.embedded.data-directory** | The location where the queue should save its contents when the parameter `spring.artemis.embedded.persistent` is enabled. It should be a folder on the filesystem. |
| **spring.artemis.port** | Which port should the queue listen on. |
| **spring.artemis.host** | Which host should the queue accept connections from. If set to `*` then it will accept from everywhere. *(Default value: localhost)* |

### Generator Application

This application's goal is to fill the Queue Application with downloadable document locations (links).

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.artemis.port** | The port of the queue where the application should connect and the document locations should be sent. *(Default value: 61616)* |
| **spring.artemis.host** | The host of the queue where the application should connect and the document locations should be sent. *(Default value: localhost)* |

### Downloader Application

This application is responsible for reading out the document locations from the Queue Application and downloading it's contents.

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.artemis.port** | The port of the queue where the application should connect and the document locations should be sent. *(Default value: 61616)* |
| **spring.artemis.host** | The host of the queue where the application should connect and the document locations should be sent. *(Default value: localhost)* |
| **loa.downloader.version-number**        | This version number will be saved to the database for every document that has been crawled. Later on, if it will be necessary to run cleanup or fixing database tasks that are specific to a given version will be checked by the value of this version number. This way it will be easier to fix bugs or database inconsistencies introduced by a specific crawler version. Please do not change this otherwise the official migration/fixer utilities are not going to be usable. |
| **loa.downloader.executor.thread-count** | How many downloads should run simultaneously. Usually, this number should be set according to your network or storage device (HDD/SSD) speed. If you want to tune the collecting speed of documents then increase this as long as one of them is fully saturated. Be careful however, if you have a subpar router or networking infrastructure then many simultaneous requests could cause timeouts, overheating on routers and thus making the tuning of this parameter counter-intuitive. *(Default value: 250)* |
| **loa.downloader.executor.queue-length** | How many locations do we want to pre-calculate. This queue are fed by the source subsystem with URL locations to crawl and is being consumed by the downloader subsystem. If you set this parameter too high it could cause out of memory errors while if it is set to too low then most of the download threads could idle. The suggested value is between 1000 - 50000 depending on the available memory. *(Default value: 1000)* |
| **loa.source.name**                      | The name of the source location. This name will be saved to the database for every crawled document. It could be helpful for statistics collection or in identifying bugs and errors with specific sources. *(Default value: unknown)* |
| **loa.source.type**                      | Describes the type of the source. Could be either `file` or `commoncrawl`. If the value is file then the location data will be loaded from a local file. If it is commoncrawl then the parser will start loading and parsing urls from the [Common Crawl](http://commoncrawl.org/) corpus. *(Default value: file)* |
| **loa.source.commoncrawl.crawl-id**      | Used only when `loa.source.type` is set to `commoncrawl`. The id of the Common Crawl crawling sentence. For example the [2019 January](http://commoncrawl.org/2019/01/january-2019-crawl-archive-now-available/)'s id is CC-MAIN-2019-04. You can acquire the crawl id for each month's corpus [here](http://commoncrawl.org/the-data/get-started/). |
| **loa.source.commoncrawl.warc-id**       | Used only when `loa.source.type` is set to `commoncrawl`. Every month's Common Crawl crawling sentence is built from multiple [WARC](https://en.wikipedia.org/wiki/Web_ARChive) files (mostly around 64000). This is the id of the WARC file that the parsing should start from. When you first start crawling a month's crawl sequence this should be 1. When the downloader opens a new WARC file it will print it's id to the console. If you need to stop the crawler and want to re-start it from where it stopped then write down the last crawled WARC id and set this parameter to it. |
| **loa.source.file.location**             | Used only when `loa.source.type` is set to `file`. The location of the source file on the disk. It's not a problem if it contains non-pdf files. |
| **loa.source.file.encoding**             | Used only when `loa.source.type` is set to `file`. It can be set to `none` or gzip. If it's set to `none` then the file will be read as a non-compressed file. If it's set to `gzip` then it will be red as a gzipped file, being unzipped on the fly. *(Default value: none)* |
| **loa.stage.location**                   | The location where the document files are first downloaded. After some validation and occasionally modification (compression etc) it is moved to the vault. |
| **loa.checksum.type**                    | The type of the hashing algorithm used to create the document's [checksum](https://en.wikipedia.org/wiki/Checksum). At the moment only `SHA-256` is available for this purpose. *(Default value: sha-256)* |
| **spring.data.mongodb.host**             | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**             | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**                | The password to access the database named `loa` on the MongoDB database server. |

### Indexer Application

WIP

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.data.mongodb.host**                    | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**                    | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**                | The password to access the database named `loa` on the MongoDB database server. |
| **loa.vault.client.host**                | WIP |
| **loa.vault.client.port**                | WIP |
| **loa.indexer.database.host**            | WIP |
| **loa.indexer.database.port**            | WIP |
| **loa.indexer.sleep-time**               | WIP |

### Web Application

WIP

#### Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.data.mongodb.host**                    | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**                    | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**                | The password to access the database named `loa` on the MongoDB database server. |
| **loa.vault.client.host**                | WIP |
| **loa.vault.client.port**                | WIP |
| **loa.indexer.database.host**            | WIP |
| **loa.indexer.database.port**            | WIP |