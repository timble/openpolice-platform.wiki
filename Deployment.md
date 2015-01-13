### Install Capistrano gem

Initially, the installation of Capistrano is easy, just execute these commands:

sudo gem install capistrano
sudo gem install newrelic_rpm

The first line will install Capistrano, the second command installs New Relic support.

## Deploying code

To deploy the application, go to {police_repository}/scripts/capistrano and execute this command:

**For staging:**

`cap staging deploy` or simple `cap deploy`

**For production:**

`cap production deploy`

### Database migration

Go to {repository}/scripts/capistrano and execute 

**cap deploy:migrations **

to have capistrano run the Phpmig migration. This will have Phpmig loop through the {repository}/scripts/phpmig/migrations directory, and execute every migration which has not been applied. Example:

    cd {repository}/scripts/capistrano
    cap deploy:migrations

### Rollback

Go to {repository}/scripts/capistrano and execute:

    cd {repository}/scripts/capistrano
    cap deploy:rollback

**Note**: Capistrano rollback doesn't rollback database automatically. To rollback database changes, ssh into the server and execute phpmig rollback:

    cd /var/www/v2.lokalepolitie.be/capistrano/current/scripts/phpmig
    phpmig rollback

Updating Nginx

We are including the Nginx configuration in the repository. If you need to update the Nginx configuration with the latest version that has been deployed to the server, simply execute the following commands on both production and staging to apply the new changes:

    $ sudo rsync -vr --delete --exclude="sites-enabled/*" /var/www/v2.lokalepolitie.be/capistrano/current/install/custom/nginx/ /etc/nginx/
    $ **sudo /usr/sbin/nginx -t** # Check the new configuration for errors
_the configuration file /etc/nginx/nginx.conf syntax is ok
configuration file /etc/nginx/nginx.conf test is successful_
    $ sudo /etc/init.d/nginx restart</pre>

Make sure everything still works!