## Collecting
### Incoming feed
RSS or Atom feed from some site
  
* `key`
* `title`
* `link` 
* `description`

### Feed item
Item parsed from **incoming feed**, stored in **feed items repository** and used to create **outcoming feed**  

* `key`
* `feedKey`
* `title`
* `link`
* `description`

### Feed items repository
Repository for store **feed items**  

* `loadFeedItems(feedKey)`
* `deleteFeedItems(feedItemIds)`
* `storeFeedItems(feedKey)`

### Feed items service

* `loadFeedItems(feedKey)`
* `updateFeedItems(deletedFeedItemKeys, feedItems)`

### Incoming feed update
Process that reads **incoming feed** and merged new **feed items** with **feed items** that stored already in **feed items repository**  
**Note** _It is better to know maximum count of items per feed while merging rather while storing_
### Incoming feed update task
Set of parameters that need for **incoming feed update** and some additional information  

* `key`
* `incomingFeedKey`

### Incoming feed update task repository
Repository for store **incoming feed update tasks**
### Incoming feed update task scheduler
Scheduler that determine current **incoming feed update task**
### Incoming feed update task scheduler context
Set of **incoming feed update task scheduler** parameters stored between its launches
### Incoming feed update task scheduler context repository
Repository for store **incoming feed update task scheduler context**
### Feed updater
Scheduled process that performs **incoming feed update** for **incoming feed task** received from **incoming feed update scheduler**
## Interfaces
### User interface
Web interface for **user** operations
### Admin interface
Web interface for **admin** operations
### Outcoming feed
Feed that was generated from all **feed items** stored in **feed items repository** for given **incoming feed**
### RSS output interface
Returns **outcoming feed** serialized into RSS Feed format 
## Actors
### User
Somebody who can login using Google Account, and have access to **user interface**
### Admin
Somebody who can login using Google Account, and have access to **admin interface**
### Client
Somebody who use **RSS output interface** for receive RSS feeds