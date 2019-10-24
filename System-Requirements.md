It's important to mention the hardware requirements of collecting and handling documents. If you only want to gather a few million documents then that could be done on a home PC. However, if you want to collect & store a massive amount then purpose-built hardware is necessary. This hardware is not necessarily expensive. Also if you want to collect 24/7 then having a machine that doesn't consume a lot of wattages is recommended where electricity prices are high.

Collecting and indexing have quite different requirements as well so we split the hardware requirements section into two separate chapters.

The requirements mentioned here could be built from used/commodity hardware if necessary.

### Collecting

Collecting is less resource-intensive (other than HDD of course) and cheaper than indexing the documents but doesn't provide any search capability.

Memory requirements for collecting vary on your failure rate. If you have lots of URLs that fail to download then storing those failures in the database will require quite a lot of RAM. However, if you have a small failure rate then storing even 5-10 millions of rows could be done with just 2-6 GB RAM.

#### Collecting small amounts (1 - 25 million)

* **CPU**: [Intel Pentium G4400](https://ark.intel.com/content/www/us/en/ark/products/88179/intel-pentium-processor-g4400-3m-cache-3-30-ghz.html) or similar
* **Memory**: 8-24 GB DDR3/DDR4 (depending on download failure rate)
* **Disc space**: ~20-30 TB

#### Collecting medium amounts (25 - 100 million)

WIP...

#### Collecting massive amounts (100 - 500+ million)

WIP...

### Indexing

Indexing is much more CPU and memory intensive than collecting but requires a lot less disk space. Indexing should either be run on a different machine than collecting or the memory and disc requirements should be added together.

You can do the indexing on any machine that has sufficient memory requirements, but without a proper CPU, your indexing speed could be slow.

#### Indexing small amounts (1 - 25 million)

* **CPU**: [Intel Core i5-7700](https://ark.intel.com/content/www/us/en/ark/products/97128/intel-core-i7-7700-processor-8m-cache-up-to-4-20-ghz.html) or similar
* **Memory**: 64 GB
* **Disc space**: 256-512 GB (SSD preferred)

#### Indexing medium amounts (25 - 100 million)

WIP...

#### Indexing massive amounts (100 - 500+ million)

WIP...
