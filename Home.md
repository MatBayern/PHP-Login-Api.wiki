# Welcome to the PHP-Login-Api wiki!
Welcome to the wiki Page. Here i will show you how to install to implemt this application on your Webserver.
## Requirements :page_with_curl:
- Webserver
- PHP 7.3 +
- Database
- PHP xml mysql extension
- SSL encryption (if you planning to open it to the internet)
## How to install it on Ubuntu 20.04
### Database and PHP Setup
At first install PHP:
<br>
```
sudo apt install php php-mysql php-xml
```

After that install apache2:
<br>
```
sudo apt install apache2
```

Install the database I recommend using Mariadb:

```
sudo apt install mysql-server
```

After you finished this steps its time to setup a user if using MySQL-Server just fowllow this steps:

```
sudo mysql -u root
```
 
to login as the root user of the database-server. Now its time to create a database where your tables get placed in:

```
CREATE DATABASE 'yourDB';
``` 

Chose whatever name you want and replace the `yourDB` with it.

```
CREATE USER 'user1'@localhost IDENTIFIED BY 'password1';
```

In this case, we use the ‘localhost’ host-name and not the server’s IP. This practice is commonplace if you plan to SSH in to your server, or when using the local client to connect to a local MySQL server. Substitute user1 and password1 with the credentials for the user you are creating.
<br>
Now you give the user just created the rights he needs that this application works:
<br>
```
GRANT SELECT, INSERT, UPDATE, DELETE,CREATE ON 'yourDB'.* TO 'user1'@localhost;
```

for yourDB and user1 just put in the names you chose before!

```
FLUSH PRIVILEGES;
```

It’s crucial to refresh the privileges once new ones have been awarded with the command.
### Implementing the login system
Download the login system from <a href="https://github.com/MatBayern/PHP-Login-Page/releases">here</a>. Then unzip the files in the root dictionary of your webserver in Apache `/var/www/html`. Then open <br>`http://yourdomain.example/install` and put in your credentails of your just created user and hit the install button. Then you have to create an admin account. After you created the admin account delete the install folder with:
```
sudo rm -r /var/www/html/install
```

