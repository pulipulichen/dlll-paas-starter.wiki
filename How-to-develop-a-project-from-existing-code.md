# Database connection

Modify the database connection with environment variables.

For example, WordPress's database connection configuration is written in `/app/wp-config.php`

````php
// original /app/wp-config.php

// ** Database settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', 'database_name_here' );

/** Database username */
define( 'DB_USER', 'username_here' );

/** Database password */
define( 'DB_PASSWORD', 'password_here' );

/** Database hostname */
define( 'DB_HOST', 'localhost' );
````

Please modify the configuration with environment variables:
````php
// /app/wp-config.php in DLLL PAAS starter

// ** Database settings - You can get this info from your web host ** //
/** The name of the database for WordPress */
define( 'DB_NAME', $_ENV["DATABASE_MYSQL_DATABASE"] );

/** Database username */
define( 'DB_USER', $_ENV["DATABASE_MYSQL_USERNAME"] );

/** Database password */
define( 'DB_PASSWORD', $_ENV["DATABASE_MYSQL_PASSWORD"] );

/** Database hostname */
define( 'DB_HOST', $_ENV["DATABASE_MYSQL_HOST"] );
````

----

# Data path

## Configurable data path 

We recommend you put the data directory out of `/app/`.

For example, we can set the Moodle's data path in `/app/config.php`:

````php
// original /app/config.php

$CFG->dataroot  = '/home/example/moodledata';
````

Please modify the configuration with environment variables:

````php
// /app/config.php in DLLL PAAS starter

$CFG->dataroot  = $_ENV["DATA_PATH"];
````

## Fixed data path 

If the project need data path in `/app`, please modify the `/config/project.yaml`

````yaml
// /config/project.yaml
app:
  data_path: /app/wp-content/
````

----

# Website root URL

You can use following environment variables to setup the website root URL:

* **WWW_ROOT**: for example `//dlll-paas-starter.pudding.paas.dlll.pulipuli.info`
* **WWW_ROOT_HTTP**: for example `http://dlll-paas-starter.pudding.paas.dlll.pulipuli.info`
* **WWW_ROOT_HTTPS**: for example `https://dlll-paas-starter.pudding.paas.dlll.pulipuli.info`

For example, we can set the Moodle's data path in `/app/config.php`:

````php
// original /app/config.php

$CFG->wwwroot   = 'http://example.com/moodle';
````

Please modify the configuration with environment variables:

````php
// /app/config.php in DLLL PAAS starter

$CFG->wwwroot   = $_ENV["WWW_ROOT_HTTPS"];
````

----

# Environment variables

[Please read this article to get more information about environment variables](Application-Code)