This is still a draft, discussion in [#105](https://github.com/owncloud/news/issues/105)

## Data structures

### Folders

```js
[
    {
        "parentId": 0,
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
        "status": 2, // 2 means unread, 4 means starred. Can be combined e.g. 6 is starred and unread
        "lastModified": 1366299808,
        "id": 17866
    }, // etc
]
```

## REST

### Folders

* **GET /folders**: Returns all folders
* **GET /folders/{folderId}**: Returns the folder with the id folderId 
* **POST /folders**: Creates a new folder. Parameters:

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
* **GET /items**: Returns a list with all items. Parameters:
```js
{
    limit: 10, //  the number of items that should be returned
    offset: 31, // only items lower than this id, 0 for the newest ones
    type: 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    id: 12 // the id of the folder or feed, Use 0 for Starred and All
}
```

* **GET /items/new**: Returns a list with all updated and new items. Parameters:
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