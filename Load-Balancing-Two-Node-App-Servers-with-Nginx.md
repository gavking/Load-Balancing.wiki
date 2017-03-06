These are instructions on how I set up two Node.js servers that are load balanced by an NGINX server using Docker Containers.

This was performed on a Windows 10 Home host with the Docker Toolbox installed. In this setup Docker runs inside a VirtualBox Linux host. For the purposes of this article we will name this virtual host the "VM-HOST".

## Create two Node containers  

I followed the instructions from here to create a Node Web Application inside a Docker Container:  

https://nodejs.org/en/docs/guides/nodejs-docker-webapp/  

... except I used an alternate build command to create an image called “node-web-app”:  

`docker build -t node-web-app .`  

To test the image we can create a container and forward port 8080 from host to the container:  

`docker run -p 8080:8080 -d --name some-name node-web-app`

You should now be able to open a web browser and go to http://HOST-VM-IP:8080, and see "Hello World". Run `docker-machine ls` to get the IP for VM-HOST if you don't know it already.

Just to clarify the Port situation. Note that the Node Application Server we created is listening on Port 8080 and when we created the docker image we exposed port 8080 on the container. When we setup the NGINX Load Balancer we will point it to port 8080 on the Node Containers. The two Node containers and the NGINX container will be on the same default Docker Network so they should all be able to communicate.  

Create two containers from the node-web-app image, making sure to give them different names e.g. node-app1, node-app2:  

`docker run -d --name (node-app1 or node-app2) node-web-app`  

I went into the node-app2 and edited the server.js file so the “Hello World” message read “Hello World from App Server 2”.  

`$ docker exec -it <container id> /bin/bash`

This will enable us to test that the servers are actually being load balanced. When NGINX routes to node-app1 we will see “Hello World” and when it routes to node-app2 we will see “Hello World from App Server 2”.  

Restart node-app2 to apply the changes to server.js:  

`docker container restart node-app2`  

## Create an NGINX container  

Create a new container from the official image on Docker Hub and call it nginx-lb, also forward port 80 to the host vm port 80. This way we can access the server from the http://VM-HOST-IP:80, which we can also do to test it is ok:  
 
`docker run -p 80:80 -d --name nginx-lb nginx`  

## Edit the NGINX conf file to set up Load Balancing  

First get the IP addresses for the two Node containers:  

`docker inspect container_name`  

Open a terminal inside the container nginx-lb:  

`docker exec -it nginx-lb /bin/bash`  

Change directory to the nginx folder where the nginx.conf file is:  

`cd /etc/nginx`

[Optional] Take a backup of nginx.conf into a backup folder. 

`mkdir backup`   

`cp nginx.conf ./backup` 

Open nginx.conf in a text editor such as "Vi" or "Nano", delete its contents and replace with this ensuring you replace the IP's of the two upstream servers with those for your Node containers: 

    user nginx;
    worker_processes 1;
    error_log	/var/log/nginx/error.log warn;
    pid 	/var/run/nginx.pid;

    events { 
     worker_connections 1024;
    }
    
    http{
        upstream servers {
            server 172.xx.xx.xx:8080;
            server 172.xx.xx.xx:8080;
        }

        server{
            listen 80;
            location / {
                proxy_pass http://servers;
            }
        }
    }  
  
Restart the NGINX container to apply changes:  

`docker container restart nginx-lb`  

## Testing it all Works

If you don't know it already, get the IP of VM-HOST:  

`docker-machine ls`

Open a web browser and navigate to the http://VM-HOST-IP:80 (e.g. 192.xx.xx.xx:80). You should see the content from node-app1, "Hello World". If you refresh the page you should then see content from node-app2, “Hello World from App Server 2”. Refreshing the page alternates between the content because by default NGINX uses the round-robin algorithm for load-balancing.
