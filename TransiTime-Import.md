# Importing GTFS data to the database
Import data for each one of your agencies. There's also a meta "ActiveRevisions" table in the database which needs to be incremented in order to match your import.
```
java \
  -Xmx1024M \
  -Dtransitclock.logging.dir=/tmp \
  -Dtransitclock.configFiles=/usr/local/transitclock/config/AGENCY.xml  \
  -jar transitclock/target/GtfsFileProcessor.jar \
  -storeNewRevs \
  -gtfsZipFileName /PATH/TO/YOUR/GTFS.zip \
  -maxTravelTimeSegmentLength 400
java \
  -Xmx1024M \
  -Dtransitclock.logging.dir=/tmp \
  -Dtransitclock.configFiles=/usr/local/transitclock/config/SECONDARYAGENCY.xml  \
  -jar transitclock/target/GtfsFileProcessor.jar \
  -storeNewRevs \
  -gtfsZipFileName /PATH/TO/YOUR/SECONDARYGTFS.zip \
  -maxTravelTimeSegmentLength 400

mysql -u "DB_USER" -p"DB_PASS" -D "DB_NAME" -e "UPDATE ActiveRevisions SET configRev=configRev+1,travelTimesRev=travelTimesRev+1;"
mysql -u "DB_USER" -p"DB_PASS" -D "SECONDARY_NAME" -e "UPDATE ActiveRevisions SET configRev=configRev+1,travelTimesRev=travelTimesRev+1;"
```
_Tips_
You may change `-gtfsZipFileName /local/archive.zip` to `-gtfsUrl http://remote/path.zip` or `-gtfsDirectoryName /local/folder` in these commands depending on the location and format of your feed.