### Installation

First ssh to the server.

Then enter the following command:
```
cd /var/www
```
So your terminal looks like this:
```
root@dev-server-markdale:~# cd /var/www
root@dev-server-markdale:/var/www# 
```
Now clone the repo with
```
mkdir markdale_frontend
cd markdale_frontend
git clone https://github.com/MarkdaleMGMT/frontend-methods.git .
```

Now we have to configure NGINX to display our dashboard. We can access the config file with the command:
```
sudo nano /etc/nginx/sites-available/default
```
Which should prompt the terminal to open up the below file:

<img width="500" alt="image1" src="https://user-images.githubusercontent.com/40908164/51008126-66d2cc00-1518-11e9-985b-1c545770fc62.png">

Now we want to add the following block to the config file within the server block.
Scroll down and copy and paste the below block as shown in the image.

```
location /dashboard{
                alias /var/www/markdale_frontend;
                try_files $uri $uri/ /index.html =404;
}
location /frontend {
                proxy_pass http://localhost:3001;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection ’upgrade’;
                proxy_set_header Host $host;
                proxy_cache_bypass $http_upgrade;
}
```

<img width="500" alt="image2" src="https://user-images.githubusercontent.com/40908164/51008226-ebbde580-1518-11e9-96ef-085e75cfa0c0.png">

> Note: The server_name should be showing your server ip instead.

Now press control + x, and then press y to confirm that you wish to save your edits, and then press enter to ensure you are overriding the previous config file.

Then to check if your updates have the correct syntax, enter the following:
```
sudo nginx -t
```
Which should result in:
```
root@dev-server-markdale:~# sudo nginx -t
nginx: [warn] server name "http://165.227.35.11/" has suspicious symbols in /etc/nginx/sites-enabled/default:46
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
root@dev-server-markdale:~# 
```
> Note: The warning can be ignored

Finally, restart NGINX with the following:
```
sudo systemctl restart nginx
```
Which results in:
```
root@dev-server-markdale:~# sudo systemctl restart nginx
root@dev-server-markdale:~# 
```
The dashboard should now be hosted on http://server-ip/dashboard


### Setup Front-end Server


Follow the set up instructions

```text
cd /var/www/markdale_frontend
npm run start
```
Now we want to connect our frontend APIs to the database, so we have to update the config.js file. So lets open our mySQL configs with:
```
sudo nano mysql.js
```
Then in the text editor replace the host field with your **server ip**, replace the user field with the mySQL username you created (normally **app**), replace the password field with your mySQL password, and replace the database field with the database name (normally **live**). 
> Note: For _all fields_ mentioned above **besides** the host field, ensure there are quotations marks around the value you input. i.e the username looks like username: 'app'

Then press **control + x** to save and leave the text editor.

Go into the server directory
```
cd server
```

Install project dependencies
```
npm install
```

Ensure that the server is configured to run on port 3001, this can be verified by looking at the port variable in frontend_server.js file

```
//frontend_server.js
const port = 3001 // port
```

Start the node server using pm2

```text
pm2 start frontend_server.js
```


View the logs for the front-end server

```text
pm2 log frontend_server
```

Sample output. The front-end server is running on port 3001

![image](https://user-images.githubusercontent.com/8964380/52172049-a5356280-2735-11e9-86e6-8db89b814537.png)

To view the status of the running servers type the following command 

```text
pm2 status
```

You will see an output similar to the screenshot below, which indicates that **frontend\_server** with **ID** **0** and **server** \(core server\) with **ID 1** is **online**. We will need this id to interact with the deployment.

![image](https://user-images.githubusercontent.com/8964380/52172084-51774900-2736-11e9-8f80-2709663fd4b0.png)
