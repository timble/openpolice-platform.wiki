* [Extract admin](#extract-admins)
* [Update Nooku Platform](#update-nooku-platform)

## Extract admins

To get a list of all administrator accounts, you can use the [/scripts/admins/admins.php](https://github.com/belgianpolice/internet-platform/blob/master/scripts/admins/admins.php) script. This script is available on both versions of the platform.

Log in via SSH to the production server and execute these commands

    $ cd /var/www/lokalepolitie.be/capistrano/current/scripts/admins

or, if you need to the admins from v2 platform:

    $ cd /var/www/v2.lokalepolitie.be/capistrano/current/scripts/admins 
    $ php admins.php

A users.csv file will be created in the same directory. You can download this file to your desktop by running this command on your local machine:

    $ scp police-production:/var/www/lokalepolitie.be/capistrano/current/scripts/admins/users.csv ~/Desktop/
or for v2:

    $ scp police-production:/var/www/v2.lokalepolitie.be/capistrano/current/scripts/admins/users.csv ~/Desktop/

Don't forget to clean-up, remove the generated users.csv file from the server:
    
    $ rm users.csv

## Update Nooku Platform

To update Nooku Framework, go to scripts/update and run the update script.

    cd scripts/update
    sh update.sh

The script first creates a backup of the custom directories (components, themes, scripts, etc). Then it replaces the content of the entire repository with Nooku Framework. After that it moves the custom files back into the repository.

Custom directories are stored in update.sh in the dirs variable, see example below.

    dirs=(
      "application/admin/component/foobar"
      "application/site/component/foobar"
      "application/component/foobar"
    )

If you add a custom directory, you need to update this list too, otherwise it will be removed on update.