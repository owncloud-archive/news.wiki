On bigger hosted installations, content of inactive users might add up a lot. Think of a user adding a couple of feeds and then abandoning the app: the updater adds more and more unread articles which pile up over time.

In order to solve this issue, an app should be created that records when users accessed the News app the last time. Furthermore a cronjob which is run regularely checks for inactive users. 

If a user did not open the News app or call the API after an admin configurable time, the user receives a mail that tells him that his data in the News app will be deleted in a user configurable time if he does not access the app or API again.

If the user ignores the mail and does not access the app nor API again, all folders, feeds band items belonging to the user are deleted

# Implementation Hints

Each time ownCloud is accessed, you need to match the URL and the logged in user and bump the last accessed time in the database. You need to do this inside the **newsinactiveusers/appinfo/app.php**:

```php
<?php
// in this example, the app is called NewsInactiveUsers and is in a folder newsinactiveusers
use OCP\AppFramework\App;
// this class will contain the logic
use OCA\NewsInactiveUsers\Activity\ActivityRecorder;

$app = new App('newsinactiveusers');
$app->query(ActivityRecorder::class)->recordActivity();
```

The code for checking the URL and user lives in the **ActivityRecorder** class inside **newsinactiveusers/activity/activityrecorder.php** and might look something like this (keep in mind that you need to define your database tables in **newsinactiveusers/appinfo/database.xml**!):

```php

```

Next you will want to add a cronjob that takes care of deleting users. The job itself is registered in the **newsinactiveusers/appinfo/app.php** file like this:

```php
<?php
// in this example, the app is called NewsInactiveUsers and is in a folder newsinactiveusers
use OCP\AppFramework\App;
// this class will contain the logic
use OCA\NewsInactiveUsers\Activity\ActivityRecorder;
use OCP\BackgroundJob;
use OCA\NewsInactiveUsers\Cron\Cron;

$app = new App('newsinactiveusers');
$app->query(ActivityRecorder::class)->recordActivity();
Backgroundjob::addRegularTask(Cron::class, 'run');
```

The cronjob class itself is in **newsinactiveusers/cron/cron.php**, basically just calls another method on the **ActivityRecorder** class (**checkInactiveUsers) and looks like this:

```php
<?php
use OCP\AppFramework\App;

class Cron {

	public static function run() {
		$app = new App('newsinactiveusers');
		$app->query(ActivityRecorder::class)->checkInactiveUsers();
	}

}
```