
This document is a detailed walk-through of running the application on a new DigitalOcean Droplet (Linux distribution) provisioned with MySQL and phpMyAdmin.
# Project Setup

##  Connect to your remote instance

From the command line, ssh into the remote instance, replace **&lt;ip\_address&gt;** with the IP of your server

```text
ssh root@<ip address>
```

You will see the following welcome message. From this message **save the phpMyAdmin login credentials**

```text
Welcome to Ubuntu 18.04.1 LTS (GNU/Linux 4.15.0-38-generic x86_64)

 * Documentation:  https://help.ubuntu.com
 * Management:     https://landscape.canonical.com
 * Support:        https://ubuntu.com/advantage

  System information as of Wed Dec 12 15:06:24 UTC 2018

  System load:  0.0               Processes:           111
  Usage of /:   9.0% of 24.06GB   Users logged in:     0
  Memory usage: 48%               IP address for eth0: <server_ip_address>
  Swap usage:   0%

  Get cloud support with Ubuntu Advantage Cloud Guest:
    http://www.ubuntu.com/business/services/cloud

 * Canonical Livepatch is available for installation.
   - Reduce system reboots and improve kernel security. Activate at:
     https://ubuntu.com/livepatch

63 packages can be updated.
0 updates are security updates.


*** System restart required ***
********************************************************************************

Welcome to DigitalOcean's One-Click MySQL/phpMyAdmin Droplet.
To keep this Droplet secure, the UFW firewall is enabled.
All ports are BLOCKED except 22 (SSH), 80 (HTTP), 443 (HTTPS), and 3306 (MySQL).

In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: admin
    Password: xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx

On the server:
 * The MySQL root password is saved in /root/.digitalocean_password
 * Certbot is preinstalled. Run it to configure HTTPS.

For help and more information, visit http://do.co/mysql1804

```

Credentials to login into phpMyAdmin

```text
In a web browser, you can view:
 * The MySQL/phpMyAdmin One-Click Quickstart guide: http://do.co/mysql1804#start
 * phpMyAdmin: http://<server_ip_address>/phpmyadmin
    Username: <user_name>
    Password: <php_my_admin_password>

```

**Ensure that phpMyAdmin installation is free of any errors.**

This step prevents a common error that occurs where phpMyAdmin throws a lot errors about implementing Countable despite not having to/already have had implemented it.

 Type the following command an hit enter:

```text
sudo sed -i "s/|\s*\((count(\$analyzed_sql_results\['select_expr'\]\)/| (\1)/g" /usr/share/phpmyadmin/libraries/sql.lib.php
```

You should see an empty prompt after the command is executed, indicating that the execution was successful

## Prerequisites

To be able to run the project we need node, npm and git to be installed on the server. If you already have these packages, you may skip this section. 

**Login to the server via ssh and update the packages using the following command:** 

```
apt-get update
```

**Install nodeJS , npm and git**

```text
apt-get install nodejs npm git
```

**Confirm installation by entering the following commands**

```text
node -v
npm -v
git --version
```

Sample output:

```text
root@phpmyadmin-ayesha:~# node -v
v8.10.0
root@phpmyadmin-ayesha:~# npm -v
3.5.2
root@phpmyadmin-ayesha:~# git --version
git version 2.17.1
```

**Install pm2 which is a process management tool for node**

```text
npm install pm2@latest -g
```

**Verify the installation**

```text
pm2 --version
```

Sample Output:

```text
root@phpmyadmin-ayesha:~# pm2 --version
3.2.3
```



{% hint style="success" %}
 At this point you have all the required packages installed on your instance
{% endhint %}

#### Application Configuration

Configure the above database credentials in the node application by changing the variable database\_pass in index.js. Replace &lt;ip\_address&gt; with ip address of your server and &lt;db\_password&gt; with the password configured in the above section.

```javascript
// development database credentials
const database_pass = {
    host: '<ip_address>',
    user: 'app',
    password: '<db_password>',
    database: 'live',
    multipleStatements: true
}

```

## Architecture
![image](https://user-images.githubusercontent.com/8964380/52172435-f7c64d00-273c-11e9-8337-a92495ad6b07.png)


The application will have a single web-based interface which is connected to two back-end servers \(NodeJS\):

1. Front-end Server

* this contains all APIs required by the user interface \(e.g. authentication, signing up, etc ...\)
* running on port 3001

2. Core back-end server: 

* this contains all transaction related APIs \(transaction methods, getting trial balance,etc \)
* running on port 3000

These two servers will communicate with a single MySQL database.
**You will be only developing the frontend server, connection to the backend server will be from API calls to the backend developer.**


