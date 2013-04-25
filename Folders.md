## Get all folders

* **Method**: GET
* **Route**: /folders
* **Parameters**: none
* **Returns**:
```js
[
    {
        "name": "Media",
        "id": 79
    }, 
    // etc
]
```

## Get one folder

* **Method**: GET
* **Route**: /folders/{folderId}
* **Parameters**: none
* **Returns**:
```js
{
    "name": "Media",
    "id": 79
}
```

## Create a folder
Creates a new folder and returns a new folder object

* **Method**: POST
* **Route**: /folders
* **Parameters**: 
```js
{
    "name": "folder name"
}
```
* **Returns**:
```js
{
    "name": "Media",
    "id": 79
}
```

## Delete a folder
Deletes a folder with the id folderId and all the feeds it contains

* **Method**: DELETE
* **Route**: /folders/{folderId}
* **Parameters**: none
* **Returns**: nothing

## Update a folder
Only the name can be updated

* **Method**: PUT
* **Route**: /folders/{folderId}
* **Parameters**: 
```js
{
    "name": "folder name"
}
```
* **Returns**: nothing


