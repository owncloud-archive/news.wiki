## Data structures

### Folders

```js
[
    {
        "parentId": 0,
        "name": "Media",
        "userId": "admin",
        "opened": true,
        "id":79
    }, // etc
]
```

### Feeds
```js
[
    {
        "userId": "admin",
        "urlHash": "e8ada04c061ba245b33727dd1c8cb316",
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
        "guidHash": "5f885222559c1e02706c2dd6824920c1",
        "guid": "tag:www.archlinux.org,2013-04-10:\/news\/netctl-is-now-in-core\/",
        "url": "https:\/\/www.archlinux.org\/news\/netctl-is-now-in-core\/",
        "title": "netctl is now in [core]",
        "author": "Florian Pritz",
        "pubDate": 1365602946,
        "body": "<p>Florian Pritz wrote:<\/p>\n<p>Meet netctl..<\/p>",
        "enclosureMime": "audio/ogg",
        "enclosureLink": "http://link/to.ogg",
        "feedId": 651,
        "status": 2,
        "lastModified": 1366299808,
        "id": 17866
    }, // etc
]
```

## REST

### Folders

* **GET /folders**: Returns all folders
* **GET /folders/{folderId}**: Returns the folder with the id folderId 
* **POST /folders**: Creates a new folder. A JSON object is passed with:

```js
{
    name: "folder name",
    folderId: 0 //  id of the parent folder, 0 for root
}
```
* **DELETE /folders/{folderId}**: Deletes a folder with the id folderId and all the feeds it contains
* **PUT /folders/{folderId}**: Updates a folder. A JSON object is passed with:

```js
{
    name: "folder name",
    folderId: 0 //  id of the parent folder, 0 for root
}
```