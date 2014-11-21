## Installation instructions

1. Install a webserver and php module on the server which should be monitored  
example (ubuntu): `sudo apt-get update && sudo apt-get install apache2 php5`
2. Copy all files from the repo to your webserver data directory  
example directory: _/var/www/html/_
3. make the _config.json_ file writable for the webserver:  
example: `sudo chown www-data /var/www/html/config.json && sudo chmod 644 /var/www/html/config.json`
4. finished! Open up the webservers address in a browser to start monitoring.

## Usage instructions
