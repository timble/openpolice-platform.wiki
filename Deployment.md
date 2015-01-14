## Deploying code

To deploy the application, go to {police_repository}/scripts/capistrano and execute:

**For staging:**

    cap staging deploy

**For production:**

    cap production deploy

### Database migration

To have capistrano run the Phpmig migration execute:

    cap staging deploy:migrations

This will have Phpmig loop through the [/scripts/phpmig/migrations](https://github.com/belgianpolice/internet-platform/tree/master/scripts/phpmig/migrations) directory, and execute every migration which has not been applied.

### Rollback

To rollback the latest deploy execute:

    cap staging deploy:rollback

**Note**: Capistrano rollback doesn't rollback database automatically. To rollback database changes, SSH into the server and execute phpmig rollback:

    cd /var/www/v2.lokalepolitie.be/capistrano/current/scripts/phpmig
    phpmig rollback

### Updating Nginx

We are including the Nginx configuration in the repository. If you need to update the Nginx configuration with the latest version that has been deployed to the server, simply execute the following commands on both production and staging to apply the new changes:

    $ sudo rsync -vr --delete --exclude="sites-enabled/*" /var/www/v2.lokalepolitie.be/capistrano/current/install/custom/nginx/ /etc/nginx/
    $ sudo /usr/sbin/nginx -t # Check the new configuration for errors
_the configuration file /etc/nginx/nginx.conf syntax is ok
configuration file /etc/nginx/nginx.conf test is successful_
    $ sudo /etc/init.d/nginx restart</pre>

Make sure everything still works!