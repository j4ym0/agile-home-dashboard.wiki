# Authentication

```
public const SECURE_LOGIN = true;
```
Controls whether the dashboard requires login authentication

Set to true to enable password protection when accessing the dashboard

Set to false to disable the login requirement. Only use this if the site is accessed locally and by trusted users.



# Database Configuration
```
public const dbConfig = [
    'db_type' => 'mysql', // sqlite or mysql
```
Specifies which database system to use (mysql or sqlite)

The application will use the corresponding configuration block below

## MySQL Configuration
```
'mysql' => [
    'host' => '192.168.0.2',
    'dbname' => 'agile_dashboard',
    'username' => 'agile_dashboard_user',
    'password' => 'agile_dashboard_password',
    'charset' => 'utf8mb4'
],
```
host: Database server IP/hostname

dbname: Name of your MySQL database

username: Database user with access privileges

password: Password for the database user

charset: Character encoding (utf8mb4 supports full Unicode including emoji)


## SQLite Configuration
```
'sqlite' => [
    'path' => '/database/database.sqlite' // or ':memory:' for in-memory DB
]
```
path: File path for the SQLite database file

'/database/database.sqlite' creates the file in the database volume on docker. This can then be mounted on the host for persistent data.

:memory: uses RAM instead (faster but temporary), will only last until the container is shutdown



# Session & Security Settings

```
public const SESSION_NAME = 'AHD_SESSION';
```
Custom name for the PHP session cookie (helps prevent session fixation attacks)

```
public const SESSION_LIFETIME = 86400; // 24 hours
```
How long a login session remains valid (in seconds)

86400 sec = 24 hours

```
public const TOKEN_LIFETIME = 2592000; // 30 days
```
Lifetime for remembering the logged in user

2592000 sec = 30 days



# Cookie Settings

```
public const COOKIE_PATH = '/';
```
The path on the server where cookies are available

```
public const COOKIE_DOMAIN = ""; // Set to your domain
```
Domain that the cookie is available to (leave empty for current domain)

For multiple subdomains: .yourdomain.com

```
public const COOKIE_SECURE = false; // HTTPS only
```
true: Cookies only sent over HTTPS

false: Cookies sent over HTTP or HTTPS

Should be false unless you are using the site on a local HTTPS webserver and not the container

```
public const COOKIE_HTTPONLY = true;
```
true: Cookies inaccessible to JavaScript (protects against XSS)

Should always be true for session cookies
