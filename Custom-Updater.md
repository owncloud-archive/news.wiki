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