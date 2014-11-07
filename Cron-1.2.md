ownCloud does not require people to install threading or multiprocessing libraries. Because the feed update process is mainly limited by I/O, parallell fetching of RSS feed updates can speed up the updating process a lot. 

To run the updates via an external threaded script the cron updater has to be disabled. To do that go to the admin section an uncheck the "Use ownCloud cron" checkbox or open **owncloud/data/news/config/config.ini** set:

```js
useCronUpdates = true
```
to 

```js
useCronUpdates = false
```
First install the **requests** library that the updater depends on:

    sudo pip install -r bin/requirements.txt

Then start your updater script (USERNAME must be a user with admin rights):

    python3 bin/updater.py --user USERNAME --password PASSWORD http://yourcloud.com

To get an overview over all available commands run:

    python3 bin/updater.py -h

## Self signed certificates
Should you use a self signed certificate over SSL, first consider getting a free valid cert signed by [startssl.com](startssl.com). If you don't want to get a valid certificate, you need to add it to the installed certs:

    cat /path/to/your/cert/cacert.pem >> /usr/local/lib/python3.2/dist-packages/requests/cacert.pem

The directories might vary depending on your distro and Python version.

# Create your own updater script

To enable people to write their own update scripts, API routes have been created.

## Get feed ids and usernames for all feeds

* **Status**: Implemented in 1.203
* **Authentication**: Requires admin user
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

## Trigger cleanup before update
This is used to clean up the database. It deletes folders and feeds that are marked for deletion

* **Status**: Implemented in 1.601
* **Authentication**: Requires admin user
* **Method**: GET
* **Route**: /cleanup/before-update
* **Returns**: Nothing


## Trigger a feed update

* **Status**: Implemented in 1.601
* **Authentication**: Requires admin user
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

## Trigger cleanup after update
This is used to clean up the database. It removes old read articles which are not starred

* **Status**: Implemented in 1.601
* **Authentication**: Requires admin user
* **Method**: GET
* **Route**: /cleanup/after-update
* **Returns**: Nothing