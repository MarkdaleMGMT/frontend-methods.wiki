First ssh into your server.

Go to the directory where the project is
```
cd /var/www/markdale_frontend
```
Make sure you are in the <branch_name> branch
```text
git checkout <branch_name>
```
Fetch updates \(objects and references\) from the remote repository **origin**

```text
git fetch origin
```

Merge the changes from the branch **&lt;branch\_name&gt;** of remote repository into your local repository
```
git pull origin <branch_name>
```
Start npm
```
npm run start
```

Follow the prompted instructions.

Finally run:

```
pm2 restart all
```

Now your code is updated.