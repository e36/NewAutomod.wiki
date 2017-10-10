# The configuration of Elasticsearch search engine

The configuration of Elasticsearch search engine is relatively straight-forward. For Debian based systems the easiest way to acquire Elasticsearch is from https://www.elastic.co/downloads/elasticsearch . Elasticsearch requires at least java 8, so make sure you meet that requirement before starting

1. via CLI just taking care to select the right version number which may become out of date in the future

`wget https://artifacts.elastic.co/downloads/elasticsearch/elasticsearch-5.6.2.deb`

2. Install the `.deb` file with

`dpkg -i elasticsearch-5.6.2.deb`

3. Congratulations, you now have a functioning installation of Elasticsearch, but there are a few configuration settings we should probably change
* use your favourite text editor to edit the following file `/etc/elasticsearch/elasticsearch.yml` and look for the following line: `#path.data: /var/lib/elasticsearch` uncomment the line and change the path to where your heart desires, if you want to change the data directory (this is where the bulk of the data will live). Remember to `chown` and `chgrp` the folder to the elasticsearch user or else there will be complaints that it cannot access the directory. Also make sure that elasticsearch user can access all of the directories leading up to your chosen folder, or more permission errors will follow
* The other configuration settings that are noteworthy is `network.host` and `http.port` which you can set to whatever makes sense for your configuration. (set the host to `0.0.0.0` if you want to open elastic up to your network / the world)

4. We need to enable the elasticsearch service with `systemctl enable elasticsearch` and then we can start the service with `systemctl start elasticsearch`. To check if everything worked, you can run `systemctl status elasticsearch` which should give a whole bunch of output, most notably it should say `active (running)` somewhere. If it says `exited` then something went wrong, in which case go consult the logs in `/var/log/elasticsearch` for more information

5. As a last check do a `curl 127.0.0.1:9200` which should return some JSON formatted output about your specific instance of Elasticsearch

You can now start using Elasticsearch