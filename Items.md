## Get the newest item id
This is basically only needed the first time an item is being fetched. The id is used to set the current state of the reader and is used for:

* [Ensuring that marking a feed read](https://github.com/owncloud/news/wiki/Feeds#mark-items-of-a-feed-as-read) will not mark items as read that have been recently fetched without the reader and user knowing of them.
* [Ensuring that auto-paging](https://github.com/owncloud/news/wiki/Items#example) will not fetch feeds which have just been added at some place in the item list

* **Method**: GET
* **Route**: /items/newest/id
* **Parameters**: none
* **Returns**:
```js
{
    id: 13
}
```

## Get items
* **Method**: GET
* **Route**: /items
* **Parameters**: 
```js
{
    "newestItemId": 13, // only return older (lower than equal that id) items than the one with id 13
    "batchSize": 10, //  the number of items that should be returned
    "offset": 30, // return the items starting at index 30
    "type": 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    "id": 12 // the id of the folder or feed, Use 0 for Starred and All
}
```
* **Returns**:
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

### Example
Autopaging would work like this:

* Get the **first 20** items from a feed with **id 12**

* **GET /items/newest/id**: returns 2000 -> thats the lowerThanId parameter
* **GET /items**: with the parameters:
```js
{
    "newestItemId": 2000, 
    "batchSize": 20,
    "offset": 0,
    "type": 1,
    "id": 12
}
```

* Get the next **20** items:

* **GET /items**: with the parameters:

```js
{
    "newestItemId": 2000, 
    "batchSize": 20,
    "offset": 20,
    "type": 1,
    "id": 12
}
```


## Get updated items
This is used to stay up to date. The new **newestItemId** can be gotten from this request be getting the object with the highest id.
* **Method**: GET
* **Route**: /items/updated
* **Parameters**: 
```js
{
    "lastModified": 123231, // returns only items with a lastModified timestamp >= than this one
                            // this may also return already existing items whose read or starred status
                            // has been changed
    "type": 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    "id": 12 // the id of the folder or feed, Use 0 for Starred and All
}
```
* **Returns**:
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

## Get one item
* **Method**: GET
* **Route**: /items/{itemId}
* **Parameters**: none
* **Returns**:
```js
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
}
```

## Get the starred count
* **Method**: GET
* **Route**: /items/starredcount
* **Parameters**: none
* **Returns**:
```js
{
    "starredCount": 5
}
```

## Mark an item as read
* **Method**: PUT
* **Route**: /items/{itemId}/read
* **Parameters**: none
* **Returns**: nothing

## Mark an item as unread
* **Method**: PUT
* **Route**: /items/{itemId}/read
* **Parameters**: none
* **Returns**: nothing

## Mark an item as starred

* **Method**: PUT
* **Route**: /items/{feedId}/{guidHash}/star
* **Parameters**: none
* **Returns**: nothing

## Mark an item as unstarred

* **Method**: PUT
* **Route**: /items/{feedId}/{guidHash}/unstar
* **Parameters**: none
* **Returns**: nothing
