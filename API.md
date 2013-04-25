This is still a draft, discussion in [#105](https://github.com/owncloud/news/issues/105)

## Data structures

### Folders

```js
[
    {
        "name": "Media",
        "id": 79
    }, // etc
]
```

### Feeds
```js
[
    {
        "url": "http:\/\/www.cyanogenmod.com\/feed",
        "title": "CyanogenMod",
        "faviconLink": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
        "added": 1366299820,
        "folderId": 81,
        "unreadCount": 0,
        "link": "http:\/\/www.cyanogenmod.org\/",
        "preventUpdate": false,
        "id": 655
    }, // etc
]
```

### Items
```js
[
    {
        "guidHash":"5f885222559c1e02706c2dd6824920c1", // md5 hash of guid
        "guid": "tag:www.archlinux.org,2013-04-10:\/news\/netctl-is-now-in-core\/",
        "url": "https:\/\/www.archlinux.org\/news\/netctl-is-now-in-core\/",
        "title": "netctl is now in [core]",
        "author": "Florian Pritz",
        "pubDate": 1365602946,
        "body": "<p>Florian Pritz wrote:<\/p>\n<p>Meet netctl..<\/p>",
        "enclosureMime": "audio\/ogg",
        "enclosureLink": "http:\/\/link\/to.ogg",
        "feedId": 651,
        "unread": true,
        "starred": false,
        "lastModified": 1366299808,
        "id": 17866
    }, // etc
]
```

## REST

### Folders

* **GET /folders**: Returns all folders
* **GET /folders/{folderId}**: Returns the folder with the id folderId 
* **POST /folders**: Creates a new folder and returns a new folder object. Parameters:

```js
{
    name: "folder name"
}
```
* **DELETE /folders/{folderId}**: Deletes a folder with the id folderId and all the feeds it contains
* **PUT /folders/{folderId}**: Updates a folder. Parameters:

```js
{
    name: "folder name"
}
```

### Feeds

* **GET /feeds**: Returns all feeds 
* **GET /feeds/{feedId}**: Returns the feed with the id feedId
* **POST /feeds**: Creates a new feed and returns the feed. Parameters:
```js
{
    url: 'http:\/\/path\/to\/url',
    folderId: 0 //  id of the parent folder, 0 for root
}
```

* **DELETE /feeds/{feedId}**: Deletes a feed with the id feedId and all of its  items
* **PUT /feeds/{feedId}/move**: Moves a feed with the id feedId into a new folder. Parameters:
```js
{
    folderId: 0, //  id of the parent folder, 0 for root, optional
}
```
* **PUT /feeds/{feedId}/read**: Sets all items of a feed as read. Parameters
```js
{
    highestItemId: 10, //  mark all items read lower than that id, 0 marks all read
}
```

### Items
* **GET /items/newest/id**: Returns the highest item id in JSON e.g.: 
```js
{
    id: 13
}
```
This is only needed the first time you fetch items so no newly created items will mess up the ordering by pubdate
* **GET /items**: Returns a list with all items. Parameters:
```js
{
    lowerThanId: 13, // only return older (lower id) items than the one with id 13
    batchSize: 10, //  the number of items that should be returned
    offset: 30, // return the items starting at index 30
    type: 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    id: 12 // the id of the folder or feed, Use 0 for Starred and All
}
```

---------------------------------------


Autopaging would work like this:

**Scenario**: Get the **first 20** items from a feed with **id 12**

* **GET /items/newest/id**: returns 2000 -> thats the lowerThanId parameter
* **GET /items**: with the parameters:
```js
{
    lowerThanId: 2000, 
    batchSize: 20,
    offset: 0,
    type: 1,
    id: 12
}
```
Now get the next **20** items:
* **GET /items**: with the parameters:
```js
{
    lowerThanId: 2000, 
    batchSize: 20,
    offset: 20,
    type: 1,
    id: 12
}
```

---------------------------------------


* **GET /items/updated**: Returns a list with all updated and new items. Parameters:
```js
{
    lastModified: 123231, // returns only items with a lastModified timestamp >= than this one
    type: 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    id: 12 // the id of the folder or feed, Use 0 for Starred and All
}
```
* **GET /items/{itemId}**: Returns the item with id itemId 
* **GET /items/starredcount**: Returns the starred count in JSON format: 
```js
{
    "starred": 5
}
```
* **PUT /items/{itemId}/read**: Marks the item with id itemId as read
* **PUT /items/{itemId}/unread**: Marks the item with id itemId as unread
* **PUT /items/{feedId}/{guidHash}/star**: Marks the item as starred. feedId and guidHash are unique together. guidHash is an md5 hash of the guid
* **PUT /items/{feedId}/{guidHash}/unstar**: Marks the item as unstarred