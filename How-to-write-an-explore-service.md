You can offer an explore service by fullfilling teh following API requirements. 

* **Method**: GET
* **Parameters**: 
 * **lang**: a language code of the current user

e.g.:

    http://myurl/exploreservice.php?lang=en

The following datastructure needs to be returned:
```js
{
    "Tech": [  // category
        {
            "title": "ownCloud Planet",
            "favicon": "http://owncloud.org/wp-content/themes/owncloudorgnew/assets/img/common/favicon.png",  // optional
            "url": "http://owncloud.org/news/",
            "description": "ownCloud Planet is a feed aggregator",
            "votes": 3121,  // the higher the vote count, the further up the entry will appear
            "image": "http://tuxanddroid.de/wp-content/uploads/2013/08/owncloud_logo.png",  // optional
        }, // etc
    ]
}
```

**Do not forget to implement CORS, otherwise the request will fail!**