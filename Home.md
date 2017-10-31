elastic-search
STEP 1:

Install Elastic Search

Download From:

$ wget https://download.elasticsearch.org/elasticsearch/release/org/elasticsearch/distribution/tar/elasticsearch/2.1.0/elasticsearch-2.1.0.tar.gz

$tar -xvf elasticsearch-2.1.0.tar.gz $cd elasticsearch-2.1.0/

Run: bin/elasticsearch on Unix (or) bin/elasticsearch.bat on Windows

From linux commandline
Press CTRL+Z and run
$ bg

Test: Run $ curl -X GET http://localhost:9200/

STEP 2:

Install Log Stash

DOWNLOAD:

$wget https://download.elastic.co/logstash/logstash/logstash-2.1.0.tar.gz

$ tar -xvf logstash-2.1.0.tar.gz

$ cd logstash-2.1.0/

RUN: Prepare a logstash.conf config file (refer git repo)

$ bin/logstash agent -f logstash.conf

STEP 3:

Install Kibana $ wget https://download.elastic.co/kibana/kibana/kibana-4.3.0-darwin-x64.tar.gz

Extract your archive $ tar -xvf kibana-4.3.0-darwin-x64.tar.gz $ cd kibana-4.3.0-darwin-x64

Open config/kibana.yml in an editor

Set the elasticsearch.url to point at your Elasticsearch instance (elasticsearch.url: "http://localhost:9200")

Run ./bin/kibana (or bin\kibana.bat on Windows)

STEP 4:

Open the Kibana from web browser. http://yourhost.com:5601

Click Settings

Enter item_elig* in the search term.

Add that as a default.

Click the Discover

Top Right corner click the timestamp. Change it to today or this week.

The data will be populated!!

Start searching and querying the ELASTIC SEARCH WITH KIBANA and Log-Stash !