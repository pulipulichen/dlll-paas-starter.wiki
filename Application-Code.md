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
````
# Database

## Enable databases

Following databases could be used in the application:
- mysql: MySQL https://dev.mysql.com/doc/connectors/en/
- pgsql: PostgreSQL https://www.postgresql.org/docs/
- sqlite: SQLite https://www.sqlite.org/quickstart.html
- mongo: MongoDB https://www.mongodb.com/docs/manual/
- neo4j: Neo4j https://neo4j.com/product/cypher-graph-query-language/

You can enable databases in **database.enabled_drivers** in `/config/project.yml`.

````yaml
database: 
  enabled_drivers:
  - mysql
  - sqlite  
  - pgsql 
  - neo4j
  - mongo
````
## Use database via environment variables

The configuration of databases are set in environment variables. You can use the environment variables to connect the database after you enable the database in configuration.

### For MySQL:
 * DATABASE_MYSQL_HOST
 * DATABASE_MYSQL_DATABASE
 * DATABASE_MYSQL_USERNAME
 * DATABASE_MYSQL_PASSWORD

### For PostgreSQL:
 * DATABASE_PGSQL_HOST
 * DATABASE_PGSQL_DATABASE
 * DATABASE_PGSQL_USERNAME
 * DATABASE_PGSQL_PASSWORD

### For SQLite:
 * DATABASE_SQLITE_HOST: This is a path to **database.sqlite**

### For MongoDB:
 * DATABASE_MONGO_HOST
 * DATABASE_MONGO_DATABASE
 * DATABASE_MONGO_USERNAME
 * DATABASE_MONGO_PASSWORD

### For Neo4j:
 * DATABASE_NEO4J_HOST: Please use "bolt" to connect Neo4j.
 * DATABASE_NEO4J_DATABASE
 * DATABASE_NEO4J_USERNAME
 * DATABASE_NEO4J_PASSWORD

Example code to connect Neo4j in PHP:
````php
<?php
require_once $_ENV["PHP_VENDOR"].'/vendor/autoload.php';
use \Laudis\Neo4j\DriverFactory;
use \Laudis\Neo4j\ClientBuilder;
use \Laudis\Neo4j\Types\Node;
use \Laudis\Neo4j\Types\CypherList;
use \Laudis\Neo4j\Types\CypherMap;
use \Laudis\Neo4j\Authentication\Authenticate

$client = ClientBuilder::create()
            ->withDriver('bolt', 'bolt://' . $_ENV["DATABASE_NEO4J_USERNAME"] . ':' . $_ENV["DATABASE_NEO4J_PASSWORD"] .  '@' . $_ENV["DATABASE_NEO4J_HOST"])
            ->withDefaultDriver('bolt')
            ->build();
?>
````

# Website root URL

You can use following environment variables to setup the website root URL:

* **WWW_ROOT**: for example `//dlll-paas-starter.pudding.paas.dlll.pulipuli.info`
* **WWW_ROOT_HTTP**: for example `http://dlll-paas-starter.pudding.paas.dlll.pulipuli.info`
* **WWW_ROOT_HTTPS**: for example `https://dlll-paas-starter.pudding.paas.dlll.pulipuli.info`


----

# PHP's environment variable

If you want to use Neo4j and composer packages in PHP, you should do **require_once** in follow scipt:
````php
<?php
require_once $_ENV["PHP_VENDOR"].'/vendor/autoload.php';
?>
````

The environment variable **PHP_VENDOR** is the composer installation path.

----

# Get environment variables in different languages

PHP example: (Note the **; (semicolon)**)
````php
echo $_ENV["DATA_PATH"]; // /data
````

Node.js example:
````js
console.log(process.env["DATA_PATH"]) // /data
````

Python example:
````python
import os
print(os.environ("DATA_PATH")) // /data
````

ini example:
````ini
user     = ${DATABASE_MYSQL_USERNAME}
password = ${DATABASE_MYSQL_PASSWORD}
dbname   = ${DATABASE_MYSQL_DATABASE}
host     = ${DATABASE_MYSQL_HOST}
````