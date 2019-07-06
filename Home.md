Welcome to the dockernetcore wiki!
Introduction to Docker networking

## Create a new network
```shellscript
sudo docker network create <network_name>
```
## Delete a network
```shellscript
sudo docker network remove <network_name>
```
## Connect to the network
```shellscript
sudo docker network connect <network_name> <container_name>
```
OR
```shellscript
sudo docker run --name <container_name> --network <network_name>
```