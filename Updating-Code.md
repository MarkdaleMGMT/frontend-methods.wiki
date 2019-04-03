First ssh into your server.

Go to the directory where the project is
```
cd /var/www/markdale_frontend
```
Make sure you are in the <branch_name> branch
```text
git checkout <branch_name>
```
## Regular Updates
Fetch updates \(objects and references\) from the remote repository **origin**
```text
git fetch origin
```

Merge the changes from the branch **&lt;branch\_name&gt;** of remote repository into your local repository
```
git pull origin <branch_name>
```
> Note: Currently updates are on the branch named dev.

## Force Updates
To force updates when there is a large change in code, enter the following commands:
```
git fetch --all
```
This retrieves data from the repository.
Then we want to hard reset whatever we have locally with data from a different branch.
```
git reset --hard origin/<branch_name>
```
This essentially forces a git pull and retrieves all data from **&lt;branch\_name&gt;**.

## Stash
If you receive any errors pulling, with an error mentioning local changes, like below:
```
error: Your local changes to the following files would be overwritten by merge:
	dashboardAdmin.js
Please commit your changes or stash them before you merge.
Aborting
```
Then run the following command:
```
git stash
```
Then pull the updated code again with:
```
git pull origin <branch_name>
```
> Note: You **MUST** run the following line afterwards:
```
npm run start
```
Then follow the prompted instructions.

Now update the database config file with
```
sudo nano mysql.js
```
And update the file accordingly.

## Running Updated Code 
 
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