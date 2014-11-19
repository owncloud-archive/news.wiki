You can offer an explore service by fullfilling teh following API requirements. 

**Method**: GET
**Parameters**: 
 **lang**: a language code of the current user

The following datastructure needs to be returned:
```js
{
    "Tech": [  // category
        {
            "title": "ownCloud Planet",
            "favicon": "http://owncloud.org/wp-content/themes/owncloudorgnew/assets/img/common/favicon.png",
            "url": "http://owncloud.org/news/",
            "description": "ownCloud Planet is a feed aggregator which",
            "votes": 3121,
            "image":
        }, // etc
    ]
}
```

**Do not forget to implement CORS, otherwise the request will fail!**