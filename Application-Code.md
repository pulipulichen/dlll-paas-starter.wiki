# Code path and configuration

* Your code are placed at `/app/` . 
* The code will be deployed to application server in the **app.app_path** in configuration `/config/project.yml`:

````yaml
app:
  app_path: /var/www/html
````

# Data's environment variable

* **DATA_PATH**: the path to keep the data in application. You can modify the configuration **app.data_path** in `/config/project.yml` .

Example usage in PHP:
````php
<?php
echo $_ENV["DATA_PATH"];
?>

# PHP's environment variable

If you want to use Neo4j and composer packages in PHP, you should do **require_once** in follow scipt:
````php
<?php
require_once $_ENV["PHP_VENDOR"].'/vendor/autoload.php';
?>
````

The environment variable **PHP_VENDOR** is the composer installation path.

