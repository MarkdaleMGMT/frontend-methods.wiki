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
git clone https://github.com/carllau999/markdale_frontend.git
```
Now enter our cloned repo with:
```
cd markdale_frontend
```
Then input your server's ip into our frontend files with the following command:
```
sed -i 's/localhost:3000/165.227.35.11/g' index.js
```
> Note: Replace 165.227.35.11 with your server ip before entering the command

Now we have to configure NGINX to display our dashboard. We can access the config file with the command:
```
sudo nano /etc/nginx/sites-available/default
```
Which should prompt the terminal to open up the below file:

<img width="500" alt="image1" src="https://user-images.githubusercontent.com/40908164/51008126-66d2cc00-1518-11e9-985b-1c545770fc62.png">

Now we want to add the following block to the config file within the server block
```
location /dashboard{
                alias /var/www/markdale_frontend;
                try_files $uri $uri/ /index.html =404;
}
```
So scroll down and copy and paste the above block as shown in the image.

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