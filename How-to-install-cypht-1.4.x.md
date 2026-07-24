# How to install cypht 1.4.x

1. Clone the project

```
git clone git@github.com:cypht-org/cypht.git --single-branch --branch 1.4.x
```

2. Create the database (if using auth_type=DB)

For the structure, I downloaded the schema from branch master (this is missing from the docs)

(https://github.com/cypht-org/cypht/blob/master/database/mysql_schema.sql)

3. Install the dependancies

```
composer install
```

4. Create the hm3.ini file from hm3.sample.ini

```
cp hm3.sample.ini hm3.ini
```

5. Edit the hm3.ini to add the details of connection: dbname, user, pass, etc.


6. Run the command 

```
php ./scripts/config_gen.php
```
This command creates a hm3.rc file which contains the hm3.ini params details in a json format without any comment. You will be able to create a user only after this command.

7. Create a user

```
php ./scripts/create_account.php username password
```

8. Create user directories for settings and attachments

```
sudo mkdir -p /var/lib/hm3/{attachments,users,app_data}
sudo chown -R www-data:www-data /var/lib/hm3/
```


