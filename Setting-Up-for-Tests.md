These are the steps with the commands:
First, you'll need to create a 'users' database with an existing higher privileged user and dump the **login-php-app.sql** file in it. 
Then, you'll have to create a user called 'admin' with its password 'teste1'. In the newer versions the (')s aren't needed.
1. Creating the 'users' database \
`create database users;`
2. Dumping info into 'users' database (from outside *mysql* console, and '#' means "as root") \
`# mysql -u root -p users < login-php-app.sql`
3. Creating the user 'admin' \
`create user 'admin'@'localhost' identified by 'teste1';`
4. Granting permissions for the user on the database \
`grant all privileges on users.* to 'admin'@'localhost';`

And it is done! \
To start testing, you don't need to set up a server, just run it with `php -S localhost:9090`. Just remember to have uncommented the mysqli extension line on the **php.ini** file of your system, if you are on *Linux*.