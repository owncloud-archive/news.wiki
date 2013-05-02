## Get items
* **Method**: GET
* **Route**: /items
* **Parameters**: 
```js
{
    "batchSize": 10, //  the number of items that should be returned
    "offset": 30, // only return older (lower than equal that id) items than the one with id 30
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

**GET /items**: 
```js
{
    "batchSize": 20,
    "offset": 0,
    "type": 1,
    "id": 12
}
```

The item with the lowest item id is 43.

* Get the next **20** items: **GET /items**: 

```js
{
    "batchSize": 20,
    "offset": 43,
    "type": 1,
    "id": 12
}
```


## Get updated items
This is used to stay up to date.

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

## Mark an item as read
* **Method**: PUT
* **Route**: /items/{itemId}/read
* **Parameters**: none
* **Returns**: nothing

## Mark an item as unread
* **Method**: PUT
* **Route**: /items/{itemId}/unread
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