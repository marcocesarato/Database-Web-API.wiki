## Installation
* Set the configuration on `config.php`. Follow the below example to register a new dataset. Tip: It's best to provide read-only database credentials here if you want read only.
* _(Optional)_ If you want enable an authentication system you must compile on the `config.php` the constant `__AUTH__` as on the example below, you need also to rename `.htaccess` to `.htaccess_base` and after rename `.htaccess_auth` to `.htaccess`
* _(Optional)_ Document the API. For this you can use auto-documentation using file `docs.php`
* _(Optional)_ Use Hooks for manage permissions (as `can_read`, `can_write`, `can_edit`, `can_delete`)

## Configuration
Edit `config.php` to include a single instance of the following for each dataset (including as many instances as you have datasets):

## Configuration
Edit `config.php` to include a single instance of the following for each dataset (including as many instances as you have datasets):

### Define API Name
```php
define("__API_NAME__", "Database Web API"); // API Name
```

### Define datasets
```php
define("__DATASETS__", serialize(array(
	'dataset' => array(
		'name' => 'database_name', // Database name
		'username' => 'user', // root is default
		'password' => 'passwd', // root is default
		'server' => 'localhost',  // localhost default
		'port' => 5432, // 3306 is default
		'type' => 'pgsql', // mysql is default
		'table_docs' => array(
			/** @example
			'table' => array(
				"column" => array(
					"description" => "Column description",
					 "example" => "1",
				),
			),
			*/
		), // For Autodocoumentation, url ex. /dataset/docs/table.html
		'table_list' => array( // Tables's whitelist (Allow only the tables in this list, if empty allow all)
			'users'
		),
		'table_blacklist' => array( // Tables's blacklist
			'passwords'
		),
		'column_list' => array( // Columns's whitelist (Allow only the columns in this list, if empty allow all)
			'users' => array(
				'username',
				'name',
				'surname'
			)
		),
		'column_blacklist' => array( // Columns's blacklist
			'users' => array(
				'password',
			)
		),
	),
)));
```

**Note:** All fields of \_\_DATASETS\_\_ (except the name of database) are optional and will default to the above.

#### Default dataset values
```php
array(
	'name' => null,
	'username' => 'root',
	'password' => 'root',
	'server' => 'localhost',
	'port' => 3306,
	'type' => 'mysql',
	'table_docs' => $docs['dataset'],
	'table_blacklist' => array(),
	'table_list' => array(),
	'column_blacklist' => array(),
	'column_list' => array(),
	'ttl' => 3600,
);
```

### _(Optional)_ Config authentication system
```php
define("__AUTH__",  serialize(array( // Set null for disable authentication
	'sqlite' => false, // Enabled save token on SQLite file
	'sqlite_database' => 'api_token', // SQLite filename (only with sqlite = true)
	'api_database' => 'dataset', // Authentication database
	'api_table' => 'api_authentications', // API token table name
	'users' => array(
		'database' => 'dataset', // Database where users are stored
		'table' => 'users', // Table where users are stored
		'columns' => array(
			'id' => 'user_id', // Id column name
			'username' => 'user_name', // Username column name
			'password' => 'password', // Password column name
			'admin' => array('is_admin' => 1) // Admin bypass condition. With this condition true API bypass all black/whitelists and permissions. Set NULL for disable
		),
		'search' => array('user_id', 'email', 'username'), // Search user by these fields
		'check' => array('active' => 1) // Some validation checks. In this case if the column 'active' with value '1'. Set NULL for disable
	),
)));
```