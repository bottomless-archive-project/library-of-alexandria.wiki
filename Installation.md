Installing the applications and the prerequisite software is quite straightforward. At this time we provide a guide to the Windows-based systems. Installing LoA on Linux systems are supported as well but requires more technical knowledge. An ideal deployment is running the apps in separate VMs or Docker containers but for the sake of simplicity, we are not doing that in this guide. In the future, we will create a more advanced guide.

### Installing Java

First, you need to download the Java 13 Runtime Environment. It's available [here](https://www.oracle.com/technetwork/java/javase/downloads/index.html). After the download is complete you should run the installer and follow the directions it provides until the installation is complete.

Once it's done, if you open a command line (write cmd to the Start menu's search bar) you will be able to use the java command. Try to write `java -version`. You should get something similar:

```
java version "13" 2019-09-17
Java(TM) SE Runtime Environment (build 13+33)
Java HotSpot(TM) 64-Bit Server VM (build 13+33, mixed mode, sharing)
```

### Installing MongoDB

Download MongoDB 4.2 from [here](https://www.mongodb.com/download-center/community). After the download is complete run the installer and follow the directions it provides. If it's possible, install the MongoDB Compass tool as well because you will need it later for administrative tasks.

### Running the Vault Application

You can download the vault application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-vault-application-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Vault Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#vault-application).

For example:

```
java -jar loa-vault-application-1.0.0-{release-number}.jar --loa.vault.location.file.path=C:\loa\vault\ --spring.data.mongodb.host=127.0.0.1 --spring.data.mongodb.port=27017
```

### Running the Queue Application

You can download the queue application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-queue-application-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Queue Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#queue-application).

### Running the Generator Application

You can download the Generator Application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-generator-application-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Generator Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#generator-application).

### Running the Downloader Application

You can download the downloader application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-downloader-application-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Downloader Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#downloader-application).

For example:

```
java -jar loa-downloader-application-1.0.0-{release-number}.jar --loa.source.name=test --loa.source.file.location=C:\loa\source.txt --loa.stage.location=C:\loa\stage\ --spring.data.mongodb.host=127.0.0.1 --spring.data.mongodb.port=27017
```

### Installing Elasticsearch

Elasticsearch is only necessary for indexing! If you only want to collect the PDF documents then it's unnecessary for you!

You can download Elasticsearch 7.4.0 [here](https://www.elastic.co/downloads/past-releases/elasticsearch-7-4-0).

After the download complete unzip it. Open a command-line client in the elasticsearch folder and run the following command:

```
.\bin\elasticsearch-plugin install ingest-attachment
```

This will install the [Ingest attachment](https://www.elastic.co/guide/en/elasticsearch/plugins/current/ingest-attachment.html) plugin.

You also need to do some slight adjustments to the default configuration.

Go to the elasticsearch/config folder. Open the jvm.options file in the text editor and edit the following parameters to adjust the memory. We suggest setting at least 12 GB of memory for Elasticsearch. Even if you don't have a lot of files.

```
-Xms1g
-Xmx1g
```

For example:

```
-Xms12g
-Xmx12g
```

If you want to change the data directory then open the config/elasticsearch.yml file, uncomment the `path.data` and write the expected data path to it.

For example:

```
path.data: C:\loa\indexer\data
```

After this is done you are ready to run Elasticsearch by going into the elasticsearch folder and writing `.\bin\elasticsearch` to the console.

### Initializing the Elasticsearch index

Without proper initialization, Elasticsearch is not able to index documents.

To initialize the document mapping you need to run an initialization command available in the [Administrator Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#administrator-application).

```
java -jar loa-database-application-{release-number}.jar --initialize-indexer ...
```

You need to provide the Elasticsearch connection parameters as well.

For example:

```
java -jar loa-database-application-{release-number}.jar --initialize-indexer --loa.indexer.database.host=127.0.0.1 --loa.indexer.database.port=9200
```

After the script finished running, Elasticsearch is ready for indexing.

### Running the Indexer Application

You can download the indexer application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-downloader-indexer-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Indexer Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#indexer-application).

For example:

```
java -jar loa-downloader-application-1.0.0-{release-number}.jar --loa.vault.location.file.path=C:\loa\vault\ --spring.datasource.url=jdbc:mysql://localhost/loa?useSSL=false&useUnicode=yes&characterEncoding=utf8&serverTimezone=UTC --spring.datasource.username=root --spring.datasource.password=root --loa.indexer.database.host=127.0.0.1 --loa.indexer.database.port=9200
```

### Running the Web Application

You can download the Web Application files at our [release](https://github.com/bottomless-archive-project/library-of-alexandria/releases) page. Please take care to choose a non "pre-release" version!

After the download is complete run the application via the following command:

```
java -jar loa-web-application-{release-number}.jar ...
```

In the place of the ... you should write the various parameters. For the available parameters check the parameter list under the [Web Application](https://github.com/bottomless-archive-project/library-of-alexandria/wiki/Applications#web-application).