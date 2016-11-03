ArtSnob opted to use Digital Ocean for its hosting needs because developer Courtney Bohrer's father, a software engineer, recommended the service for our needs. 

Following [this tutorial](https://github.com/marksteve/blog/blob/master/posts/deploy-a-flask-application-inside-a-digitalocean-droplet.md), we set up a droplet with an Ubuntu image hosted at DO's San Francisco 2 server.

1. Create the Droplet. 
2. For our image, we selected an Ubuntu stable release 14.04.
3. SSH in: 

    ```````ssh root@<DROPLET_PUBLIC_IP_ADDRESS>```````
    ```````# If you're not using default keys (id_rsa)```````
    ```````ssh root@<DROPLET_PUBLIC_IP_ADDRESS> -i <PATH_TO_PRIVATE_KEY>```````
4. 

##Database on Server-side##
Our scraper made sure to create a database on our droplet, so that our site interface could pull the data from it's local source.