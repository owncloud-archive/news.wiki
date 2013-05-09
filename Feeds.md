## Get all feeds

* **Status**: Implemented
* **Method**: GET
* **Route**: /feeds
* **Parameters**: none
* **Returns**:

**XML**:
```xml
<?xml version="1.0"?>
<ocs>
 <meta>
  <status>ok</status>
  <statuscode>100</statuscode>
  <message/>
 </meta>
 <data>
  <feeds>
   <element>
    <id>67</id>
    <url>http://planetkde.org/rss20.xml</url>
    <title>Planet KDE</title>
    <faviconLink>http://planetkde.org/favicon.ico</faviconLink>
    <added>1367254505</added>
    <folderId>6</folderId>
    <unreadCount>17</unreadCount>
    <link>http://planetkde.org/</link>
   </element>
   <!-- etc -->
  </feeds>
  <starredCount>2</starredCount>
  <newestItemId>3443</newestItemId> <!-- only sent if there are items -->
 </data>
</ocs>
```

**JSON**:
```js
{
  "ocs": {
    "meta": {
      "status": "ok",
      "statuscode": 100,
      "message": null
    },
    "data": {
      "feeds": [
        {
          "id": 39,
          "url": "http://feeds.feedburner.com/oatmealfeed",
          "title": "The Oatmeal - Comics, Quizzes, & Stories",
          "faviconLink": "http://theoatmeal.com/favicon.ico",
          "added": 1367063790,
          "folderId": 4,
          "unreadCount": 9,
          "link": "http://theoatmeal.com/"
        }, // etc
      ],
      "starredCount": 2,
      "newestItemId": 3443  // only sent if there are items
    }
  }
}
```

## Create a feed
Creates a new feed and returns the feed

* **Status**: Implemented
* **Method**: POST
* **Route**: /feeds
* **Parameters**: 
```js
{
    "url": "http:\/\/www.cyanogenmod.org\/wp-content\/themes\/cyanogenmod\/images\/favicon.ico",
    "folderId": 81 //  id of the parent folder, 0 for root
}
```
* **Return codes**:
 * **409**: If the feed exists already
 * **998**: If the feed cant be read (most likely contains errors)
* **Returns**:
**XML**:
```xml
<?xml version="1.0"?>
<ocs>
 <meta>
  <status>ok</status>
  <statuscode>100</statuscode>
  <message/>
 </meta>
 <data>
  <feeds>
   <element>
    <id>67</id>
    <url>http://planetkde.org/rss20.xml</url>
    <title>Planet KDE</title>
    <faviconLink>http://planetkde.org/favicon.ico</faviconLink>
    <added>1367254505</added>
    <folderId>6</folderId>
    <unreadCount>17</unreadCount>
    <link>http://planetkde.org/</link>
   </element>
  </feeds>
  <newestItemId>3443</newestItemId> <!-- only sent if there are items -->
 </data>
</ocs>
```

**JSON**:
```js
{
  "ocs": {
    "meta": {
      "status": "ok",
      "statuscode": 100,
      "message": null
    },
    "data": {
      "feeds": [
        {
          "id": 39,
          "url": "http://feeds.feedburner.com/oatmealfeed",
          "title": "The Oatmeal - Comics, Quizzes, & Stories",
          "faviconLink": "http://theoatmeal.com/favicon.ico",
          "added": 1367063790,
          "folderId": 4,
          "unreadCount": 9,
          "link": "http://theoatmeal.com/"
        }
      ],
      "newestItemId": 23 // only sent if there are items
    }
  }
}
```

## Delete a feed
Deletes a feed with the id feedId and all of its  items

* **Status**: Implemented
* **Method**: DELETE
* **Route**: /feeds/{feedId}
* **Parameters**: none
* **Return codes**:
 * **998**: If the feed does not exist
* **Returns**: nothing

## Move a feed to a different folder

* **Status**: Implemented
* **Method**: PUT
* **Route**: /feeds/{feedId}/move
* **Parameters**: 
```js
{
    "folderId": 0 //  id of the parent folder, 0 for root
}
```
* **Return codes**:
 * **998**: If the feed does not exist
* **Returns**: nothing

## Mark items of a feed as read

* **Status**: Implemented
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
* **Return codes**:
 * **998**: If the feed does not exist
* **Returns**: nothing