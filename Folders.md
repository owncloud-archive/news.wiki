## Get all folders

* **Status**: Implemented
* **Method**: GET
* **Route**: /folders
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
  <folders>
   <element>
    <id>6</id>
    <name>Open Source</name>
   </element>
   <!-- etc -->
  </folders>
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
    "folders": [
      {
        "id": 4,
        "name": "Media"
      }, // etc
    ]
  }
}
```

## Create a folder
Creates a new folder and returns a new folder object

* **Status**: Not implemented
* **Method**: POST
* **Route**: /folders
* **Parameters**: 
```js
{
    "name": "folder name"
}
```
* **Return codes**:
 * **409**: If the folder exists already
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
  <folders>
   <element>
    <id>6</id>
    <name>Open Source</name>
   </element>
  </folders>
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
    "folders": [
      {
        "id": 4,
        "name": "Media"
      }
    ]
  }
}
```

## Delete a folder
Deletes a folder with the id folderId and all the feeds it contains

* **Status**: Not implemented
* **Method**: DELETE
* **Route**: /folders/{folderId}
* **Parameters**: none
* **Return codes**:
 * **998**: If the folder does not exist
* **Returns**: nothing

## Rename a folder
Only the name can be updated

* **Status**: Not implemented
* **Method**: PUT
* **Route**: /folders/{folderId}
* **Parameters**: 
```js
{
    "name": "folder name"
}
```
* **Return codes**:
 * **409**: If the folder name does already exist
 * **998**: If the folder does not exist
* **Returns**: nothing