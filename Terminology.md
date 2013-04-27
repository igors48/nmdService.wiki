### Incoming feed
RSS or Atom feed from some site
### Outcoming feed
Feed that was generated from all **feed items** received from **incoming feed**
### Feed item
Item parsed from **incoming feed**, persisted in DB and used to create **outcoming feed**
### User
Somebody who can login using Google Account, and have access to **user interface**
### Admin
Somebody who can login using Google Account, and have access to **admin interface**
### Incoming feed update
Process that reads **incoming feed** and modifies **outcoming feed** with received updates, if any
### Incoming feed task
Holds set of parameters that need for **incoming feed update**
### Feed updater
Scheduled process that performs **incoming feed update** for each registered **incoming feed task**
### User interface
Web interface for user operations
### Admin interface
Web interface for admin operations