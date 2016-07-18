# Preparation

This is assuming that you are doing a full switch-over

* Check that there is enough space available. You will need (as of 2016) the following:
  * 700Gb on the system that runs cassandra for a new cassandra snapshot
  * 1Gb on the system that runs the BIE for a new BIE
  * 2Gb on any system that has the lucene name index
  * Plenty of swap space on the system that runs biocache-cli; at least 32Gb
  * 500Gb on the system that runs biocache-cli for a newly generated solr index
  * 20Gb on the system doing sampling (probably biocache-cli)
  * 300Gb on the system that runs solr
* Make a cassandra snapshot on the production system using `nodetool snapshot occ`
* Get ssh-agent running on the production cassandra system using `eval `ssh-agent`` and then `ssh-add`
* Copy *all* of the cassandra keyspace snapshots across to the new cassandra system (not just occ)
  * This will take about 8 hours
* Clear the snapshot with `nodetool clearsnapshot`
* Make a copy of the solr index on the production system using `tar cvzf ./03-07-2016-17-01/ solr-03-07-2016-17-01.tgz` using the correct timestamp instead of `03-07-2016-17-01`
* Copy the tgz over to the new solr server
  * This will take about 2 hours
* Stop the cassandra server, move the new cassandra database over to the cassandra data area and restart cassandra
* Untar the solr index, add it to the solr core list and swap it with the existing index
* Edit the preferred image list on the lists server, if you have anything to add
* Rebuild the BIE.
  * Import from the collectory. Do this first to ensure that attribution can be found
  * Import the assorted DwCAs from the import directory. Clear the first one.
  * Import the layers and regions
  * Import the wordpress pages
  * Run the link identifier matching
  * Run the image import
  * Run the occurrence count import
* Swap the online and offline bie cores in solr
* Run the rematch on the list server
* Run the rematch on the SDS server
* Clear the caches on the biocache web services
* Re-process the entire biocache
* Re-index the entire biocache
* Swap the biocache indexes
* ???
* Profit!

