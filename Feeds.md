## Get all feeds
* **Method**: GET
* **Route**: /feeds
* **Parameters**: none
* **Returns**:

```js
[
    {
        "url": "http:\/\/www.cyanogenmod.com\/feed",
        "title": "CyanogenMod",
        "faviconLink": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
        "added": 1366299820, // unix timestamp
        "folderId": 81,
        "unreadCount": 0,
        "link": "http:\/\/www.cyanogenmod.org\/",
        "preventUpdate": false,
        "id": 655
    }, // etc
]
```

## Get one feed
* **Method**: GET
* **Route**: /feeds/{feedId}
* **Parameters**: none
* **Returns**:
```js
{
    "url": "http:\/\/www.cyanogenmod.com\/feed",
    "title": "CyanogenMod",
    "faviconLink": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
    "added": 1366299820, // unix timestamp
    "folderId": 81,
    "unreadCount": 0,
    "link": "http:\/\/www.cyanogenmod.org\/",
    "preventUpdate": false,
    "id": 655
}
```

## Create a feed
Creates a new feed and returns the feed

* **Method**: POST
* **Route**: /feeds
* **Parameters**: 
```js
{
    url: "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
    folderId: 81 //  id of the parent folder, 0 for root
}
```
* **Returns**:
```js
{
    "url": "http:\/\/www.cyanogenmod.com\/feed",
    "title": "CyanogenMod",
    "faviconLink": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
    "added": 1366299820, // unix timestamp
    "folderId": 81,
    "unreadCount": 0,
    "link": "http:\/\/www.cyanogenmod.org\/",
    "preventUpdate": false,
    "id": 655
}
```

## Delete a feed
Deletes a feed with the id feedId and all of its  items
* **Method**: POST
* **Route**: /feeds/{feedId}
* **Parameters**: none
* **Returns**: nothing

## Move a feed to a different folder

Deletes a feed with the id feedId and all of its  items
* **Method**: PUT
* **Route**: /feeds/{feedId}/move
* **Parameters**: 
```js
{
    folderId: 0, //  id of the parent folder, 0 for root, optional
}
```
* **Returns**: nothing

## Mark items of a feed as read

Deletes a feed with the id feedId and all of its  items
* **Method**: PUT
* **Route**: /feeds/{feedId}/read
* **Parameters**: 
{
    newestItemId: 10, //  mark all items read lower than that id, 0 marks all read
}
```


