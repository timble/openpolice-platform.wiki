We are using [Phpmig](https://github.com/davedevelopment/phpmig) to generate and execute database migrations. The applied migrations are being stored in the _data_ database's& _migrations_ table. Phpmig queries this table to check which migrations have been executed (_up_ state) and which haven't (_down_ state).

## Migrate on server deployment

To have capistrano execute the phpmig migrations when you are deploying to either staging or production, please refer to the [[Deployment]] document.

## Install Phpmig

### Locally
Note: if you are using the Vagrant box - which you definitely should - Phpmig will be configured for use already. If not, SSH into the Vagrant box and run "police reinstall" - this should run the composer install and create the Phpmig config file.

To do this manually:

Once Composer is installed on your system, go to the **scripts/phpmig** directory and install:

    cd /path/to/police/repository/scripts/phpmig
    composer install

You can now execute Phpmig using bin/phpmig. To test your installation, type:

    bin/phpmig --version

Now copy the _config.php-example_ file to _config.php_ inside the phpmig directory and edit it.

To verify if your config file is now working, execute the following command:

    bin/phpmig status

You should get output that resembles the following: (example)

    Status  Migration ID    Migration Name 
    -----------------------------------------
        up  20120511153757  IntegrateActivities
        up  20120527220812  AddProductModules
        up  20120614234716  AllowZipAttachments

#### On the servers

On the server, we've still installed Phpmig into the global path. (eg. use _phpmig_ instead of _bin/phpmig_). Otherwise we have to run composer again on every deploy, which is a bit redundant and painfully slow because of the SS proxy. The composer approach is mostly there to get going quickly on your local environment.

To install on the server :

    cd /usr/share/
    mkdir phpmig &amp;&amp; cd phpmig

Now create the composer.json file with the following contents:

    {
      "require": {
        "php": "&gt;=5.3.1",
        "davedevelopment/phpmig": "*",
        "pimple/pimple": "*"
      },
      "config": {
        "bin-dir": "bin/"
      }
    }

If composer is not installed, you can do this using the following commands:

    curl -sS https://getcomposer.org/installer | php
    mv composer.phar /usr/local/bin/composer

Now install using the following commands:

    composer install
    ln -s /usr/share/phpmig/vendor/davedevelopment/phpmig/src/Phpmig/ /usr/share/php/Phpmig # Copy source into PHP's include_path
    ln -s /usr/share/phpmig/bin/phpmig /usr/bin/phpmig # Install executable into the global system path
    phpmig help # Test

The configuration file (which loads the environment variables) can be found at /scripts/phpmig/config.php. This file is symlinked back into the phpmig directory on each deploy.

For more information and alternative installation methods visit the official [getting started guide](https://github.com/davedevelopment/phpmig).

### Working with Phpmig

#### Create a new migration file

To create a new migration file, browse to the phpmig directory and execute the generate command. Please note that we bundle the migration files **per year**!
In order to generate a new migration file in to the correct subfolder, use the following command:

    cd {repository}/scripts/phpmig
    bin/phpmig generate AddTestTable ./migrations/`date "+%Y"` # Don't forget the current year!

This will generate a file like 20140428120659_AddTestTable.php. Open to add migration and rollback codes. By default, Phpmig generates files which are using the default Phpmig Migration class. To include multi-site support we must use our custom class! **The Phpmig configuration is setup in such a way that it won't accept migrations which extend the default class! **You will see a warning each time you run a Phpmig command if one of the migrations isn't setup correctly.

You must change the first line of the script from 

    use Phpmig\Migration\Migration;

to:

    use MyPhpmig\Police\Migration;

You can create your up() and down() queries and store them in the $this->_queries property. Our custom Migration class will take care of the rest. So up() and down() should look something as follows:

    public function up()
    {
      $this->_queries = "ALTER TABLE `about` ADD `test` INT  NULL  DEFAULT NULL  AFTER `attachments_attachment_id`;";

      parent::up();
     }

#### Selecting databases 

If you extend our custom Migration class, the given up() and down() queries will be applied to all zones. Our Migration class will fetch the list of zones from the _data_._police_zones_ table. 
To select only a part of these zones, you can setup restrictions in the init() method using a couple of different methods : 

First, you can simply filter them based on certain columns. Example

    public function init()
    {
      $this->getZones()->where('twitter', '!=', '') // Select zones which have a Twitter account
      ->where('language', '=', 2, 'AND'); // and speak French.
      
      return parent::init();
    }

You can also create a list manually - this will override any existing list. This is useful when you only need to migrate a few zones.

    $this->getZones()->set(array('5388' =&gt; 'Leuven')); // Only apply this migration to Leuven.

You can also add custom databases to the list. Make sure to call this after you have setup the necessary column filters as this will first fetch the table rows and then append your new zone. This is useful to add "special" databases, for example the 'data' or 'demo' datase. Example:

    $this->getZones()->where('language', '=', 1); // First select all the Dutch speaking zones.
    $this->getZones()->append('demo', 'Demo Database'); // Now add the demo database.

Don't forget to test this on staging properly! Always take your time when dealing with database migrations.

#### Managing migrations

From inside your phpmig directory (_{repo}/scripts/phpmig_), you can quickly see which migration files have been applied by calling status:

    bin/phpmig status

To apply or rollback a specific migration, find it's _Migration ID_ (the first part of the filename) in the status output. For example, migration id is 20120614234716. Then execute:

    bin/phpmig up 20120614234716

or
    
    bin/phpmig down 20120614234716

To run all migrations which are currently down (eg. after a merge with master branch for example), just run:
    bin/phpmig migrate