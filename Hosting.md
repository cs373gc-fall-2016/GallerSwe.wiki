ArtSnob opted to use Digital Ocean for its hosting needs because developer Courtney Bohrer's father, a software engineer, recommended the service for our needs. 

Following [this tutorial](https://github.com/marksteve/blog/blob/master/posts/deploy-a-flask-application-inside-a-digitalocean-droplet.md), we set up a droplet with an Ubuntu image hosted at DO's San Francisco 2 server.

1. Create the Droplet. 
2. For our image, we selected an Ubuntu stable release 14.04.
3. SSH in: 

    ```````ssh root@<DROPLET_PUBLIC_IP_ADDRESS>```````

4. If prompted, answer yes to permission request.
5. After setting up our virtual environment using pip and brew:

    ````apt-get install python-setuptools````

    ````easy_install -U pip````

    ````pip install virtualenv````

    ```` virtualenv venv````

    ````source venv/bin/activate````
    
    


6. we begin setup with gunicorn, a wsgi !!

    ````gunicorn -b 0.0.0.0:8000 hello_world:app````

7. You should be able to see your app working at http://<DROPLET_PUBLIC_IP_ADDRESS>:8000
8. We probably want people to access our app using port 80 or 443 (i.e. not needing to type in the port number used).
9. Hit ctrl-d to go back to root session, and then install nginx

    ```
    apt-add-repository ppa:nginx/stable
    apt-get update
    apt-get install nginx
    ```

10. We want to configure gunicorn to work with our venv

```
vim /etc/nginx/conf.d/GallerSwe.conf
```

11.We make our configuration file resemble this

```
server {
    listen 80;

    server_name _;

    access_log  /var/log/nginx/access.log;
    error_log  /var/log/nginx/error.log;

    location / {
        proxy_pass         http://127.0.0.1:8000/;
        proxy_redirect     off;

        proxy_set_header   Host             $host;
        proxy_set_header   X-Real-IP        $remote_addr;
        proxy_set_header   X-Forwarded-For  $proxy_add_x_forwarded_for;
    }
}
```

12. Disable the default Nginx page
```
vim /etc/nginx/nginx.conf
```
13. Comment out the line:
```
include /etc/nginx/sites-enabled/*;
```

14. Tell Nginx to reload its config to apply our changes.
```
service nginx reload
```

15. Go back to your app’s virtualenv and try running gunicorn again.
```
su - deploy
cd flask-hello-world
source venv/bin/activate
gunicorn hello_world:app
```

16. Should be up and running! Just add -D/--daemon to your gunicorn arguments so it runs forever
```
gunicorn -D hello_world:app
```

17. How do you kill it?
```
killall gunicorn
```

18. What if you just want to reload your app after pulling some changes?
```
killall -HUP gunicorn
```

##Database on Server-side##
Our scraper made sure to create a database on our droplet, so that our site interface could pull the data from it's local source.