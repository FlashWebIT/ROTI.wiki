Install Elasticsearch as per [their instructions](https://www.elastic.co/guide/en/elasticsearch/reference/6.8/deb.html), as Pelias needs it to store its data.
```
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add -
sudo apt-get install apt-transport-https
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
sudo apt-get update && sudo apt-get install elasticsearch
service elasticsearch start
systemctl enable elasticsearch
```
Install all of the Pelias geocoder components as it is described in [their docs](https://github.com/pelias/documentation/blob/master/pelias_from_scratch.md).
```
for repository in schema whosonfirst geonames openaddresses openstreetmap polylines api placeholder interpolation pip-service; do
	git clone https://github.com/pelias/${repository}.git # clone from Github
	pushd $repository > /dev/null                         # switch into importer directory
	npm install                                           # install npm dependencies
	popd > /dev/null                                      # return to code directory
done
```
Config

Run all of the services
```
docker run -d -p 4400:4400 pelias/libpostal-service
screen -S pelias-placeholder -dm bash -c "cd /root/pelias/placeholder; npm start"
screen -S pelias-pip -dm bash -c "cd /root/pelias/pip-service; npm start"
screen -S pelias-api -dm bash -c "cd /root/pelias/api; npm start"
```