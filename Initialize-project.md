# Requirements
* Composer.
* Localhost environment (here use xampp).
# Create project by laravel
You need to copy the source code from github because we already have sample data in the database.
```
git clone https://github.com/cvn-intern-2019/ant_man_project.git ant_man_project
````
# Connect laravel and mongodb
Change your default database connection name in config/database.php
```
'default' => env('DB_CONNECTION', 'mongodb'),
```
And add a new mongodb connection:
``` 
'mongodb' => [
    'driver'   => 'mongodb',
    'host'     => env('DB_HOST', 'localhost'),
    'port'     => env('DB_PORT', 27017),
    'database' => env('DB_DATABASE'),
    'username' => env('DB_USERNAME'),
    'password' => env('DB_PASSWORD'),
    'options'  => [
        'database' => 'admin' // sets the authentication database required by mongo 3
    ]
],
```
<em>**Note**: 
* The default username and password of mongodb is empty.
* We have configrued it so you don't need to configrue it.
</em>

# Initialize database
Open command line/terminal at your project root and enter:
```
php artisan db:seed
```
After everything's configured, try to start the project by:
```
php artisan serve
```