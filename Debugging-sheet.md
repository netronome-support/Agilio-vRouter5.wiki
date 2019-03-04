After controller reboot not all Contrail services launch properly - Perform a docker-compose down and up of the respective containers:
```
for compose in `echo analytics analytics_database config_api control config_database redis webui`
do
cd $compose 
ls
docker-compose down
docker-compose up -d
cd ..
done
```