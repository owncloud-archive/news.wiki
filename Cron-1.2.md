ownCloud does not require people to install threading or multiprocessing libraries. Because the feed update process is mainly limitted by I/O paralell fetching of RSS feed updates can speed up the updating process a lot. 

To enable people to write their own update scripts, API routes have been created.

## Get feed ids and usernames for all feeds

* **Status**: Implemented in 1.203
* **Method**: GET
* **Route**: /feeds/all
* **Parameters**: none
* **Returns**:
```js
{
  "feeds": [
    {
      "id": 39,
      "userId": "john",
    }, // etc
  ]
}
```

## Trigger a feed update

* **Status**: Implemented in 1.203
* **Method**: GET
* **Route**: /feeds/update
* **Parameters**: 
```js
{
  "userId": "john",
  "feedId": 3
}
```
* **Return codes**:
 * **HTTP 404**: If the feed does not exist
* **Returns**: Nothing
