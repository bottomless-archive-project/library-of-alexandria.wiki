Responsible for storing documents on the filesystem and making them available via a web endpoint.

## Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **loa.vault.location.type**              | Describes the type of the vault's location. Could be either `file` or `smb`. When it's set to `file` then the vault will be located on the local filesystem. When it's set to `smb` then it will be located somewhere on the network. For more information check [here](https://en.wikipedia.org/wiki/Server_Message_Block). *(Default value: file)* |
| **loa.vault.location.file.path**         | Used only when `loa.vault.location.type` is set to `file`. Path to the location of the vault on the filesystem. |
| **spring.data.mongodb.host**                    | The host location of the MongoDB database server. *(Default value: localhost)* |
| **spring.data.mongodb.port**                    | The port open for the MongoDB database server. *(Default value: 27017)* |
| **spring.data.mongodb.username**                | The username to access the database named `loa` on the MongoDB database server. |
| **spring.data.mongodb.password**                | The password to access the database named `loa` on the MongoDB database server. |
| **loa.compression.algorithm**            | This property describes what compression algorithm should be used while saving documents to the vault. The available values are `lzma`, `gzip`, `none`. [LZMA](https://en.wikipedia.org/wiki/Lempel%E2%80%93Ziv%E2%80%93Markov_chain_algorithm) have the best compression ratios while being quite CPU resource-intensive, [GZIP](https://en.wikipedia.org/wiki/Gzip) is better than no compression but a little bit worse than LZMA while having minimal CPU footprint while `none` is saving the documents without compression. *(Default value: none)* |