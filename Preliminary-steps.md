


OAI-HSS is based on Cassandra DB. To facilitate the installation and deployment procedure, we make use of docker.

Install Ubuntu-based Docker and Cassandra as follows and configure for the HSS

# INSTALL DOCKER
```
sudo snap install docker   
sudo groupadd docker       
sudo adduser $USER docker
reboot
```
# INSTALL SASSANDRA DB
```
docker ps    # Check Docker status, see comment below
docker run --name cassandra-docker -d -e CASSANDRA_CLUSTER_NAME="OAI HSS Cluster" -e CASSANDRA_ENDPOINT_SNITCH=GossipingPropertyFileSnitch mosaic5gecosys/cassandra-m5g:1.0  # Create a cassandra container for the HSS
docker exec -it cassandra-docker bash # Start an interactive session
nodetool status                       # Check the Cassandra status
cqlsh --file ./oai_db.cql 172.17.0.2  # Install the oai_db database
exit
docker start cassandra-docker            # start the container
```
>[!IMPORTANT]
> * Every time you turn on the computer you must start the cassandra-docker container.
>
> * The Cassandra status must be enabled and the IP address is (172.17.0.2).

***
|←|⌂|→|
| :---:         |     :---:      |          :---: |
| [→PREVIOUS PAGE←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)   | [→BACK TO HOME←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)     | [→NEXT PAGE←](https://github.com/leandrinho1312/4G-LTE-NSA-Network-with-Mosaic5g/wiki)    |
***
