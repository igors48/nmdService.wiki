## Collecting
### Incoming feed
RSS or Atom feed from some site
### Outcoming feed
Feed that was generated from all **feed items** received from **incoming feed**
### Feed item
Item parsed from **incoming feed**, persisted in DB and used to create **outcoming feed**
### Incoming feed update
Process that reads **incoming feed** and merged new **feed items** with **feed items** exists in DB
### Incoming feed update task
Set of parameters that need for **incoming feed update** and some statistical information
### Incoming feed update task repository
### Incoming feed update task scheduler
### Feed updater
Scheduled process that performs **incoming feed update** for **incoming feed task** received from **incoming feed update scheduler**
## Interfaces
### User interface
Web interface for **user** operations
### Admin interface
Web interface for **admin** operations
### RSS output interface
Returns **outcoming feed** serialized into RSS Feed format 
## Persons
### User
Somebody who can login using Google Account, and have access to **user interface**
### Admin
Somebody who can login using Google Account, and have access to **admin interface**