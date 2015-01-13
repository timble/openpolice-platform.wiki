The configuration file (config/config.php) requires a few custom properties to make everything run:
* **analytics**: the GA tracking code
* **google_auth_client** and **google_auth_email**: the API client (to make com:analytics work) 
* **api_zendesk**: Zendesk API token
* **sendgrid_user** and **sendgrid_key**
* **http_proxy**: the proxy required to establish outgoing connections on the SS servers. See HTTP Proxy.
* **old_codebase_root** : the path to the location of the sites/ folder in the old codebase. Required in com:uploads to import images from the old articles (/var/www/lokalepolitie.be/capistrano/shared)