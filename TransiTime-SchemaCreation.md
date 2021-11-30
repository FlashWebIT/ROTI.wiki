```
java \
  -cp Core.jar org.transitclock.applications.CreateAPIKey \
  -c "/usr/local/transitclock/config/AGENCY.xml" \
  -n "Name" \
  -u "https://url" \
  -e "email@example.com" \
  -p "000000000" \
  -d "Description"
```
```
java \
  -Dhibernate.connection.url=jdbc:mysql://localhost/DB_NAME \
  -Dhibernate.connection.username=DB_USER \
  -Dhibernate.connection.password=DB_PASS \
  -cp Core.jar org.transitclock.db.webstructs.WebAgency \
  GTFS_AGENCY_ID \
  127.0.0.1 \
  DB_NAME \
  mysql \
  0.0.0.0 \
  DB_USER \
  DB_PASS
```