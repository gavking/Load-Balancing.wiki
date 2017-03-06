Setting up two NODEJS servers that are load balanced using NGINX
Resources
https://www.youtube.com/watch?v=XdHrywooTi0
Create the two Node containers
Create the node image as above and call it node-web-app. Note that the Node Server we created is listening on Port 8080. We exposed port 8080 on the container to the host VM when we created the image. Create two containers from the node-web-app image, making sure to give them different names e.g. node-app1, node-app2:
docker run -d --name (node-app1 or node-app2) node-web-app
Because of the way we created the app in node, to see the difference between the two servers, I went into the node-app2 and edited the server.js file so the “Hello World” message read “Hello World from App Server 2”. This way every time you reload the page you can see that the load balancer is routing to a different node server. App Server 1 will show “Hello World” and App Server 2 will show “Hello World from App Server 2”.
docker container restart node-app2 - restart the node server to apply changes
Note by default these two containers and the nginx server will be on the same docker network they will all be able to communicate.
Create the Nginx container
Create container from official image and call it nginx-lb, also forward port 80 to the host vm port 80. This way we can access the server from the http://hostvm-ip:80, which we can also do to test it is ok. 
docker run -p 80:80 -d --name nginx-lb nginx 
Get the IP addresses for the Node containers (which in this case were 172.17.0.2/3):
docker inspect container_name
Edit the Nginx conf file to set up Load Balancing
docker exec -it nginx-lb /bin/bash - Go into the nginx container
cd /etc/nginx - cd to the nginx folder where the nginx.conf file is.
I installed the nano text editor at this point to make editing the conf easier (run apt-get update, and then apt-get install nano). I also backed up the file to a new backup folder before editing it.
nano nginx.conf -  opens file in editor. I deleted the contents and replaced with:  

user nginx;
worker_processes 1;
error_log	/var/log/nginx/error.log warn;
pid 	/var/run/nginx.pid;

events { 
worker_connections 1024;
}
http{
	upstream servers {
	server 172.17.0.2:8080;
	server 172.17.0.3:8080;
}
server{
	listen 80;
	location / {
		proxy_pass http://servers;
	}
}
}

Restart the nginx container to apply changes:

`docker container restart nginx-lb`

Open browser and navigate to the http://VM-machine-IP:80 (e.g. 192.168.99.100:80). Do a “docker-machine ls” to get the IP of the Host VM. You should now see that refreshing the page alternates between the content from App Server 1 which will show “Hello World” and that from App Server 2 which will show “Hello World from App Server 2”.
