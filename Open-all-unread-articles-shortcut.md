Create a directory in **owncloud/apps** called **newsopenallshortcut**. Then create a folder structure like this:
* **appinfo/**
* **js/**

Now create the following two text files in **appinfo**:

**newsopenallshortcut/appinfo/app.php**:
```php
<?php

if (class_exists('OCA\News\Plugin\Client\Plugin')) {
    \OCA\News\Plugin\Client\Plugin::registerScript('newsopenallshortcut', 'script');
}
```

**newsopenallshortcut/js/script.js**:

```xml
<?xml version="1.0"?>
<info>
    <id>newsopenallshortcut</id>
    <name>News Plugin: Open All Unread Articles In a New Tab</name>
    <description>Press shift + o to open all loaded unread articles in a new tab</description>
    <licence>AGPL</licence>
    <author>Your Name Here</author>
    <version>0.0.1</version>
    <category>other</category>
    <dependencies>
        <owncloud min-version="9.0"/>
    </dependencies>
</info>
```

**newsopenallshortcut/appinfo/info.xml**:
```js
$(document).ready(function () {
    var openAllUnread = function (number) {
        var unreadItems = $('#app-content').find('.item:not(.read)');
        unreadItems.slice(0, number).each(function (index, element) {
            var url = $(element)
                .find('.external:visible')
                .attr('href');
            $(element).trigger('click');  // mark read
            window.open(url, '_blank');
        });
    };

    var noInputFocused = function (element) {
        return !(
            element.is('input') ||
            element.is('select') ||
            element.is('textarea') ||
            element.is('checkbox')
        );
    };

    $(document).keyup(function (event) {
        // shift + o
        if (noInputFocused($(':focus')) && event.shiftKey && [79].indexOf(event.keyCode) >= 0) {
            // number of tabs to open
            openAllUnread(5);
        }
    });
});
```

Change the number in **openAllUnread(5);** to how many articles you want to open at once, e.g.:

    openAllUnread(20);

for 20 articles.