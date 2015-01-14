## FAQ

_Who should use tc-warpgate?_  
> System admins, networkers, ... well, no end-users.

_What can tc-warpgate be used for?_  
> a) To make sure that your tc configuration is working as expected! A nice visualization makes it a lot easier and more comfortable.  
> b) As an on-demand network traffic monitor/visualizer. Remember, it is not intended as a long-term monitoring solution, as tc-warpgate does not store any information on its own.

_How does it work?_  
> tc-warpgate is basically a HTML5/canvas frontend paired with a PHP backend. As you open it in your browser, the warpgate will fetch information and statistics directly from tc, parse them, and visualize them using javascript.

_Do I have to configure tc-warpgate before using it?_  
> Well, not really. See the [installation instructions below](#installation-instructions). You might want to configure the webserver it is running on.

_How does it actually look like?_
> Like this:  
> ![The warpgate in action!](http://warpgate.dl.ntcomputer.de/images/warpgate1s.jpg)  
> [Better resolution](http://warpgate.dl.ntcomputer.de/images/warpgate1.jpg)

_I have another question/concern that is not being answered! What do I do?_
> Have a look at the rest of the document, maybe the [usage instructions](#usage-instructions) might help you?  
> If not, you can [write me an email](mailto:devcybran@ntcomputer.de)!

## Features

* realtime monitoring for tc
* visualization of qdiscs and classes (and htb rate and ceil)
* configurable interface-specific maximum throughput
* commenting qdiscs and classes
* view qdisc and class statistics
* persistent storage of user-defined settings

## Caveats

* poor GUI performance on heavy traffic (reducing the particle count in _warpgate.config.js_ may help)
* though there are some checks against malformed requests, I do not guarantee security in any way. **Make sure only system admins or trusted users have access to tc-warpgate.**
* currently, additional information is only processed for htb classes (you may add a ticket requesting special treatment of other classes, together with an example tc setup for testing purposes)
* tested only using pfifo_fast, pfifo, sfq and htb. Should also work for any other qdiscs / classes though.
* the UI is not suited for mobile devices.

## Installation instructions

1. Install a webserver and php module on the server which should be monitored (if not already present)  
example (ubuntu): `sudo apt-get update && sudo apt-get install apache2 php5`
2. Copy all files from the repository to your webserver data directory  
example directory: _/var/www/html/_
3. make the _config.json_ file writable for the webserver:  
example: `sudo chown www-data /var/www/html/config.json && sudo chmod 644 /var/www/html/config.json`
4. optionally customize the webserver based on your needs (e.g. switch to https)
5. finished! Open up the webservers address in a browser to start monitoring.

## Usage instructions

### Overview

The warpgate consists of two mayor parts:

1. **The interface header**. Contains the currently selected interface name, its current throughput (2nd line) and its configured maximum throughput (3rd line).
2. **The warpgate itself**. The warpgate contains multiple rings and ring segments, of which each represents a qdisc or class. The innermost ring represents the root qdisc. The more a ring segment is filled, the higher is the load of the particular qdisc or class. The higher the overall bandwidth usage is, the more particles will spawn and move to the center of the warpgate (dequeuing).

### Navigation

1. **Select the interface to be monitored**:  
Move your mouse over the interface header. A list of all interfaces will be displayed. Simply click on any interface to select it and start monitoring it. When you move to mouse away from the interfaces list, the list will disappear after a short period of time.
2. **Adjust the maximum interface throughput**:  
By default, each interface has its maximum achievable throughput set to its link speed. This may be inappropriate under certain circumstances, for example, when an interface is used as a WAN interface but has a link speed of 1Gbps or 10Gbps.  
First, select the interface you want to edit as described in (1). Click on the maximum throughput of the selected interface (this is the 3rd line). An overlay will appear where you can enter the new maximum throughput. Be aware that it cannot be greater than the auto detected link speed. When saving, the entered maximum throughput will be stored on the server, which makes configuration necessary only once.
