# Custom Config
Custom configuration changes should be made in the file `/var/www/html/config.php` You can also change the config using environment variables e.g. `-e "SECURE_LOGIN=true"` or `-e "database__mysql__host=10.10.10.16"` (dots are translated to double _ in environment variables)

### Example config.php file
```
<?php

$CONFIG = array (
    'SECURE_LOGIN' => true,
    'database' => array (
        'type' => 'mysql',
        'mysql' => array (
            'host' => '172.17.0.1',
            'dbname' => 'agile_dashboard',
            'username' => 'agile_dashboard_user',
            'password' => 'agile_dashboard_password',
            'charset' => 'utf8mb4'
        )
    )
);
```

# Authentication

```
'SECURE_LOGIN' => true;
```
Controls whether the dashboard requires login authentication

Set to true to enable password protection when accessing the dashboard

Set to false to disable the login requirement. Only use this if the site is accessed locally and by trusted users.



# Database Configuration
```
'database' => array (
    'type => 'mysql', // sqlite or mysql
```
Specifies which database system to use (mysql or sqlite)

The application will use the corresponding configuration block below

## MySQL Configuration
```
'database' => array (
    'type' => 'mysql',
    'mysql' => array (
        'host' => '192.168.0.2',
        'dbname' => 'agile_dashboard',
        'username' => 'agile_dashboard_user',
        'password' => 'agile_dashboard_password',
        'port' => 3306,
        'charset' => 'utf8mb4'
    ),
),
```
host: Database server IP/hostname

dbname: Name of your MySQL database

username: Database user with access privileges

password: Password for the database user

port: mysql server port

charset: Character encoding (utf8mb4 supports full Unicode including emoji)


## SQLite Configuration
```
'database' => array (
    'type' => 'sqlite',
    'sqlite' => array (
        'path' => '/database/database.sqlite'
    ),
),
```
path: File path for the SQLite database file

'/database/database.sqlite' creates the file in the database volume on docker. This can then be mounted on the host for persistent data.

:memory: uses RAM instead (faster but temporary), will only last until the container is shutdown



# Session & Security Settings

```
'SESSION_NAME' => 'AHD_SESSION',
```
Custom name for the PHP session cookie (helps prevent session fixation attacks)

```
'SESSION_LIFETIME' => 86400,
```
How long a login session remains valid (in seconds)

86400 sec = 24 hours

```
'TOKEN_LIFETIME' => 2592000,
```
Lifetime for remembering the logged in user

2592000 sec = 30 days



# Cookie Settings

```
'COOKIE_PATH' => '/',
```
The path on the server where cookies are available

```
'COOKIE_DOMAIN' => '',
```
Domain that the cookie is available to (leave empty for current domain)

For multiple subdomains: .yourdomain.com

```
'COOKIE_SECURE' = false,
```
true: Cookies only sent over HTTPS

false: Cookies sent over HTTP or HTTPS

Should be false unless you are using the site on a local HTTPS webserver and not the container

```
'COOKIE_HTTPONLY' = true,
```
true: Cookies inaccessible to JavaScript (protects against XSS)

Should always be true for session cookies



# Smartlife / Tuya

```
'TUYA_SUPPORTED_PRODUCTS' => [
    'Smart Plug',
    'Smart Switch'
]
```
Filter the compatible devices linked in you Tuya account 

Current supported devices are smart plugs and smart switched. If you have other devices like "Smart Light" or "Smart Thermostat", they will be ignored if not in this list.

```
'TUYA_PAGE_SIZE' => '50'
```
Limit the amount of data received from the Tuya API, lowering this value can cause extra API calls.

Default Value is '50', this is the maximum amount of devices on the free account.

```
'TUYA_AUTO_REFRESH_INTERVAL' => 30
```
Time in seconds how often the devices on the Smartlife page are automatically refreshed. This can also be turned off on the page. More refreshes will add more API calls. but can be beneficial for the energy consumption graph.

# General

```
'LOG_LEVEL' => 'INFO'
```
Choose between DEBUG, INFO, WARNING, ERROR, CRITICAL. This is mainly for the python background service and will log to the docker sdout.

Default Value is 'INFO'