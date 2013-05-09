## Get items
* **Status**: Implemented
* **Method**: GET
* **Route**: /items
* **Parameters**: 
```js
{
    "batchSize": 10, //  the number of items that should be returned
    "offset": 30, // only return older (lower than equal that id) items than the one with id 30
    "type": 1, // the type of the query (Feed: 0, Folder: 1, Starred: 2, All: 3)
    "id": 12, // the id of the folder or feed, Use 0 for Starred and All
    "getRead": true // if true it returns all items, false returns only unread items
}
```
* **Returns**:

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
      "items": [
        {
          "id": 3443,
          "guid": "http://grulja.wordpress.com/?p=76",
          "guidHash": "3059047a572cd9cd5d0bf645faffd077",
          "url": "http://grulja.wordpress.com/2013/04/29/plasma-nm-after-the-solid-sprint/",
          "title": "Plasma-nm after the solid sprint",
          "author": "Jan Grulich (grulja)",
          "pubDate": 1367270544,
          "body": "<p>At first I have to say...</p>",
          "enclosureMime": null,
          "enclosureLink": null,
          "feedId": 67,
          "unread": true,
          "starred": false,
          "lastModified": 1367273003
        }, // etc
      ]
    }
  }
}
```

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
  <items>
   <element>
    <id>3443</id>
    <guid>http://grulja.wordpress.com/?p=76</guid>
    <guidHash>3059047a572cd9cd5d0bf645faffd077</guidHash>
    <url>http://grulja.wordpress.com/2013/04/29/plasma-nm-after-the-solid-sprint/</url>
    <title>Plasma-nm after the solid sprint</title>
    <author>Jan Grulich (grulja)</author>
    <pubDate>1367270544</pubDate>
    <body>&lt;p&gt;At first I have to say...&lt;p&gt;</body>
    <enclosureMime/>
    <enclosureLink/>
    <feedId>67</feedId>
    <unread>1</unread>
    <starred></starred>
    <lastModified>1367273003</lastModified>
   </element>
   <!-- etc -->
  </items>
 </data>
</ocs>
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
    "id": 12,
    "getRead": false
}
```

The item with the lowest item id is 43.

* Get the next **20** items: **GET /items**: 

```js
{
    "batchSize": 20,
    "offset": 43,
    "type": 1,
    "id": 12,
    "getRead": false
}
```


## Get updated items
This is used to stay up to date.

* **Status**: Implemented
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
      "items": [
        {
          "id": 3443,
          "guid": "http://grulja.wordpress.com/?p=76",
          "guidHash": "3059047a572cd9cd5d0bf645faffd077",
          "url": "http://grulja.wordpress.com/2013/04/29/plasma-nm-after-the-solid-sprint/",
          "title": "Plasma-nm after the solid sprint",
          "author": "Jan Grulich (grulja)",
          "pubDate": 1367270544,
          "body": "<p>At first I have to say...</p>",
          "enclosureMime": null,
          "enclosureLink": null,
          "feedId": 67,
          "unread": true,
          "starred": false,
          "lastModified": 1367273003
        }, // etc
      ]
    }
  }
}
```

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
  <items>
   <element>
    <id>3443</id>
    <guid>http://grulja.wordpress.com/?p=76</guid>
    <guidHash>3059047a572cd9cd5d0bf645faffd077</guidHash>
    <url>http://grulja.wordpress.com/2013/04/29/plasma-nm-after-the-solid-sprint/</url>
    <title>Plasma-nm after the solid sprint</title>
    <author>Jan Grulich (grulja)</author>
    <pubDate>1367270544</pubDate>
    <body>&lt;p&gt;At first I have to say...&lt;p&gt;</body>
    <enclosureMime/>
    <enclosureLink/>
    <feedId>67</feedId>
    <unread>1</unread>
    <starred></starred>
    <lastModified>1367273003</lastModified>
   </element>
   <!-- etc -->
  </items>
 </data>
</ocs>
```

## Mark an item as read
* **Status**: Implemented
* **Method**: PUT
* **Route**: /items/{itemId}/read
* **Parameters**: none
* **Return codes**:
 * **998**: If the item does not exist
* **Returns**: nothing

## Mark an item as unread
* **Status**: Implemented
* **Method**: PUT
* **Route**: /items/{itemId}/unread
* **Parameters**: none
* **Return codes**:
 * **998**: If the item does not exist
* **Returns**: nothing

## Mark an item as starred
* **Status**: Implemented
* **Method**: PUT
* **Route**: /items/{feedId}/{guidHash}/star
* **Parameters**: none
* **Return codes**:
 * **998**: If the item does not exist
* **Returns**: nothing

## Mark an item as unstarred
* **Status**: Implemented
* **Method**: PUT
* **Route**: /items/{feedId}/{guidHash}/unstar
* **Parameters**: none
* **Return codes**:
 * **998**: If the item does not exist
* **Returns**: nothing


## Mark all items as read

* **Status**: Implemented
* **Method**: PUT
* **Route**: /items/read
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