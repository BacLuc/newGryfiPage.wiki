# NewGryfiPage Usage
## Installation
1. requirements: apache2, php5, mysql
2. clone the project to your webroot
3. create a new database
4. run gryfenberg(2).sql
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
		'version' => '8.0.2.0',
		'dbname' => '{dbname}',
		'dbhost' => '{dbhost}',
		'dbtableprefix' => 'oc_',
		'dbuser' => '{dbuser}',
		'dbpassword' => '{dbpass}',
		'installed' => true,
		
);
```
## usage after installation
the page is now up and running. In the Backup you got is a default User admin with a default pass keines. If a concrete User is added to a group named owncloud, he is automatically added as concrete user. the owncloud login routine is modified that it also checks the concrete credentials for a username/password match.

To add a new CRUD Interface Block type, copy the folder 
/concrete5.7.3.1/application/blocks/example_extend_basic_table into
/concrete5.7.3.1/application/ (rename it)

Then edit the db.xml File, add the table(s) and columns you need.
Change the Namespace of the Controller. (it's a ps4 namespace after blocks, so ->
application/blocks/my_new_table_block -> Application\Block\MyNewTableBlock)
edit the constructor that the table(s) and column(s) you want are used. Edit the getBlockType() and getBlockTypeDescription Functions.
if you want to add or remove a possible action, override the getActions() Function.

When you finished your Block, login to concrete5.
Go to Blocktypes and install your new block. You can use it now as a normal block. 



    ``
