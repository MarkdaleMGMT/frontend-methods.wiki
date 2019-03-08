First ssh into your server.

Then enter the following:
```
cd /var/www/markdale_frontend
```

Then run:
```
git pull origin <branch_name>
```
```
npm run start
```

Follow the prompted instructions.

Finally run:

```
pm2 restart all
```

Now your code is updated.