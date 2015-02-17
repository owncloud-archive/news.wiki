This API can be used to display warnings and errors in your client if the web app is improperly configured or not working

## Get the status

* **Status**: Implemented in 5.2.4
* **Method**: GET
* **Route**: /status
* **Parameters**: none
* **Returns**:
```js
{
  "version": "5.2.4",
  "warnings": {
    "improperlyConfiguredCron": false  // if true the webapp will fail to update the feeds correctly
  }
}
```