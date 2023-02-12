This is the steps I used to creacte and deploy a nginx webserver via docker for my docker project.

Steps:
Enter the following commands:

$ mkdir docker-nginx-demo

$ cd docker-nginx-demo

$ touch docker-compose.yaml

$ mkdir src

$ echo "SYS265 Cameron's Docker nginx Page" > src/index.html

$ vim docker-compose.yaml

Enter the following into the file:

version: "3"

services:
    client:
        image: nginx
        ports:
            - 8000:80
        volumes:
            - ./src:/usr/share/nginx/html

Finally start the new server via the following command:

$ docker-compose up --detach


The server is now up and running and can be navigated to through a browser. In my case the screenshot below shows the web page via WKS01's browser. 

<img width="493" alt="Screen Shot 2023-02-12 at 6 20 08 PM" src="https://user-images.githubusercontent.com/89947377/218344883-9eb0d5d2-b161-4b9b-87f8-ebe023bee8c2.png">



Steps are from the guide linked below:
https://dev.to/aminnairi/quick-web-server-with-nginx-on-docker-compose-43ol