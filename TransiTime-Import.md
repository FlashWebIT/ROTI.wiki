Import data for each one of your agencies.
```
java \
  -Xmx1024M \
  -Dtransitclock.logging.dir=/tmp \
  -Dtransitclock.configFiles=/usr/local/transitclock/config/AGENCY.xml  \
  -jar transitclock/target/GtfsFileProcessor.jar \
  -gtfsZipFileName /PATH/TO/YOUR/GTFS.zip \
  -maxTravelTimeSegmentLength 400
```