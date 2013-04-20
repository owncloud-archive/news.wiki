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