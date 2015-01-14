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

### Updating Nginx configuration

If you make changes to the Nginx config, you can easily reload it using the `cap production nginx:reload` command. See the [Creating a new site](https://github.com/belgianpolice/internet-platform/wiki/Creating-a-new-site) page for more info.