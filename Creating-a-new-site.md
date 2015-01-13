Creating a new site on the v2 platform can be done through Capistrano. To create a new site on production, issue this command:

    cd <repo>/scripts/capistrano
    cap production site:create

Note: The staging server will sync all new sites from production automatically each night. Only when testing the capistrano command should you use staging. (Changes will be lost after sync!)

Capistrano will ask you all the details it needs to continue. After the succesful creation of the site, you will get a Nginx directive. Without this directive, Nginx doesn't know this new site should be sent to the v2 codebase! These directives look something like this:

    location  ~ "^/(1234)(?:/.*)?$" {
      include /etc/nginx/conf.d/proxy.inc;
      break;
    }

Clone the infrastructure repository if you don't have it already.

Add that directive to nginx/conf.d/v2.inc or nginx/conf.d/v2.stage.inc depending on the status of the new zone: 

* If the should only be available through http://new.lokalepolitie.be/<zone>, add it the v2.stage.inc.
* To make sure the zone is live and available through http://www.lokalepolitie.be/<zone>, move it to the v2.inc file.

Commit your changes and push the master branch. Simply ask Capistrano to reload the config (on both production and staging - the config is exactly the same on all servers!) using this command:

    cap staging production nginx:reload

Note: If you want to release a site and move it from new.lokalepolitie.be to www.lokalepolitie.be, simply move the directive out of the v2.stage.inc file and into the v2.inc file!