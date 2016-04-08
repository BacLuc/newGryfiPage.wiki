# NewGryfiPage Usage
## Installation
1. requirements: apache2, php5, mysql
2. clone the project to your webroot
3. create a new database
4. run setup.sql
5. adapt the config files:

newGryfiPage/concrete5.7.3.1/application/config/database.php:
```PHP
<?php
return array(
		'default-connection' => 'concrete',
		'connections' => array(
				'concrete' => array(
						'driver' => 'c5_pdo_mysql',
						'server' => '{dbhost}',
						'database' => '{dbname}',
						'username' => '{dbuser}',
						'password' => '{dbpass}',
						'charset' => 'utf8'
				)
		)
		
);
```

newGryfiPage/concrete5.7.3.1/application/config/concrete.php: (Just for redactor (edit block helper))
```PHP
<?php
return array(
		'editor' => array(
				'plugins' => array(
						'selected' => array(
								/*'undoredo',
								'underline',
								'concrete5lightbox',
								'specialcharacters',
								'table', 
								'fontfamily',
								'fontsize', 
								'fontcolor',*/
						)
				)
		)
		
		
);
```
newGryfiPage/owncloud/config:
```PHP
<?php
define('DEBUG', true);
$CONFIG = array(
		'instanceid' => 'ocmgc85x4umd',
		'passwordsalt' => 'CeeTjNqube4uIg02q6K9I0ZDFavIl0',
		'secret' => 'sMLjkKJoq97SfnTR59SE8fA2zvfeqcSDO4LHxdaQ38zzPQH',
		'trusted_domains' => array(
				0 => 'localhost'
		),
		'datadirectory' => '{pathToYourProject}/owncloud/data',
		'overwrite.cli.url' => '{webpath to your owncloud folder}',
		'dbtype' => 'mysql',
		'version' => 'version' => '8.2.2.2', //or your version
		'dbname' => '{dbname}',
		'dbhost' => '{dbhost}',
		'dbtableprefix' => 'oc_',
		'dbuser' => '{dbuser}',
		'dbpassword' => '{dbpass}',
		'installed' => true,
		
);
```
## usage after installation
the page is now up and running. In the Backup you got is a default User admin with a default pass password. If a concrete User is added to a group named owncloud, he is automatically added as concrete user. the owncloud login routine is modified that it also checks the concrete credentials for a username/password match.
It's the environment for my other Projects, most important: [https://github.com/BacLuc/basic_table_package](https://github.com/BacLuc/basic_table_package), which is a package for concrete5 to make basic crud functionality easy
