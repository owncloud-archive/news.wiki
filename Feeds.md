## Get all feeds
* **Method**: GET
* **Route**: /feeds
* **Parameters**: none
* **Returns**:

```js
{
    "starredCount": 2323,
    "newestItemId": 2112, // use this for marking feeds read 
    "feeds": [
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
}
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
    "url": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
    "folderId": 81 //  id of the parent folder, 0 for root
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

* **Method**: DELETE
* **Route**: /feeds/{feedId}
* **Parameters**: none
* **Returns**: nothing

## Move a feed to a different folder

* **Method**: PUT
* **Route**: /feeds/{feedId}/move
* **Parameters**: 
```js
{
    "folderId": 0, //  id of the parent folder, 0 for root
}
```
* **Returns**: nothing

## Mark items of a feed as read

* **Method**: PUT
* **Route**: /feeds/{feedId}/read
* **Parameters**: 
```js
{
    // mark all items read lower than equal that id
    // this is mean to prevent marking items as read which the client/user does not yet know of
    "newestItemId": 10 
}
```