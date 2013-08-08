ownCloud does not require people to install threading or multiprocessing libraries. Because the feed update process is mainly limited by I/O, parallell fetching of RSS feed updates can speed up the updating process a lot. 

To run the updates via an external threaded script the cron updater has to be disabled. To do that open **dependencyinjection/dicontainer.php** and set:

```php
$this['useCronUpdates'] = true;
```
to 

```php
$this['useCronUpdates'] = false;
```

Then start your updater script:

    python3 bin/updater --user USERNAME --password PASSWORD http://yourcloud.com

If you want to use it as a cronjob, you can use a definition like this one:

```bash
# /etc/cron.d/owncloud-news: crontab entries for owncloud news updates

USER=<Your admin user>
PASS=<Your admin password>
URL=<Your URL>
PATH=<Your local owncloud path>

*/15 * * * *       www-data    cd $PATH/apps/news/ && python3 bin/updater.py --runonce --user $USER --password $PASS $URL

# EOF
```

To get an overview over all available commands run:

    python3 bin/updater -h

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

## Trigger cleanup
This is used to clean up the database. It removes old read articles which are not starred and deletes folders and feeds that are marked for deletion

* **Status**: Implemented in 1.203
* **Authentication**: Requires admin user
* **Method**: GET
* **Route**: /cleanup
* **Returns**: Nothing


## Trigger a feed update

* **Status**: Implemented in 1.203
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