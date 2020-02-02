This application's goal is to provide an abstraction layer between the applications.

## Workflow

The Queue Application is a simple glue between the [Vault Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Vault-Application), Downloader Application, and Generator Application. It exists to make these applications tightly coupled and scalable.

## Parameters

| Parameter                                | Description   |
| ---------------------------------------- |:------------- |
| **spring.artemis.embedded.persistent** | Should the queue persist its contents to the filesystem. If it's set to true and the parameter `spring.artemis.embedded.data-directory` is configured, then the contents of the queue will be persisted between runs. *(Default value: true)* |
| **spring.artemis.embedded.data-directory** | The location where the queue should save its contents when the parameter `spring.artemis.embedded.persistent` is enabled. It should be a folder on the filesystem. |
| **spring.artemis.port** | Which port should the queue listen on. |
| **spring.artemis.host** | Which host should the queue accept connections from. If set to `*` then it will accept from everywhere. *(Default value: localhost)* |
