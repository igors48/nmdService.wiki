## Collecting
### Feed
RSS or Atom feed from some site
  
* `key`
* `title`
* `link` 
* `description`

### Feed item
Item parsed from **feed**, stored in **feed items repository** and used to create **outcoming feed**  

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

### Feed update
Process that reads **feed** and merged new **feed items** with **feed items** that stored already in **feed items repository**  
**Note** _It is better to know maximum count of items per feed while merging rather while storing_
### Feed update task
Set of parameters that need for **feed update** and some additional information  

* `key`
* `feedKey`

### Feed update task repository
Repository for store **feed update tasks**
### Feed update task scheduler
Scheduler that determine current **feed update task**
### Feed update task scheduler context
Set of **feed update task scheduler** parameters stored between its launches
### Feed update task scheduler context repository
Repository for store **feed update task scheduler context**
### Feed updater
Scheduled process that performs **feed update** for **feed update task** received from **feed update scheduler**
## Interfaces
### User interface
Web interface for **user** operations
### Admin interface
Web interface for **admin** operations
### Outcoming feed
Feed that was generated from all **feed items** stored in **feed items repository** for given **feed**
### RSS output interface
Returns **outcoming feed** serialized into RSS Feed format 
## Actors
### Bot
Background process that periodically starts **feed updater** and provides **RSS output interface**
### User
Somebody who can login using Google Account, and have access to **user interface**
### Admin
Somebody who can login using Google Account, and have access to **admin interface**
### Client
Somebody who use **RSS output interface** for receive RSS feeds