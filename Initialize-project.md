# Requirements
* Composer.
* MongoDB.
* Apache and Php (we use xampp).
# Create project by laravel
   - You need to copy the source code from github because we already have sample data in the database.
```
git clone https://github.com/cvn-intern-2019/ant_man_project.git
````
   - rename file .evn.example to .evn in project folder.
   - Install all dependency libary by run command in your project folder.
````
composer install
````
   - copy default_avatar.png, antman_avatar.png from public/images/resource to storage/app/public/avatars
   - create storage link using below command.
```
php artisan storage:link
````
# Connect laravel and mongodb
   - You can change default database connection name in .evn and config/database.php or you can use our default value.
   - Create default data, search index by using command in your project directory.
````
php artisan db:seed
````
<em>**Note**: 
* The default username and password of mongodb is empty.
* We have configured it so you don't need to configure it.
</em>

# Start server
Run in localhost by using command in your project directory.
```
php artisan serve
```
Run in private network by using apache.