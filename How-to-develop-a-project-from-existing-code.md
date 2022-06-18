# Database connection

Modify the database connection with environment variables.

For example, WordPress's database connection configuration is written in `wp-config.php`

````php
// wp-config.php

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
// wp-config.php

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

# Environment variables

[Please read this article to get more information about environment variables](Application-Code)