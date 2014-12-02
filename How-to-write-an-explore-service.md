This API requires version **4.2.0+**

If you are using the News app in your company/community it might be interesting to offer your users a bunch of easily to discover default feeds. You could also create a website where people can add and upvote news feeds like bigger cloud feed readers like Feedly do it or even convert their APIs into a service for the News app  (if someone wants to provide one for the News app, feel free to contact us by creating an issue in the bug tracker).

Therefore you can change the URL in the config/admin interface to point to a different URL and implement your own service by implementing the following RESTful routes:

* **Format**: JSON
* **Method**: GET
* **Parameters**: 
 * **lang**: The language code (e.g. de-DE or en) for the current user. If none is given you should default to en. This makes it possible to ship feeds to users by language.

example request:

    GET http://myurl/exploreservice.php?lang=en

The following data structure needs to be returned:
```js
{
 "Tech": [  // category
  {
   "title": "ownCloud Planet",
   "url": "http://owncloud.org/news/",  // link to the page so the user can view it
   "feed": "http://owncloud.org/feed/",  // link to the exact feed location so we can test if the user uses it already
   "description": "ownCloud Planet is a feed aggregator",
   "votes": 3121,  // the higher the vote count, the further up the entry will appear
   "favicon": "http://owncloud.org/wp-content/themes/owncloudorgnew/assets/img/common/favicon.png",  // optional
   "image": "http://tuxanddroid.de/wp-content/uploads/2013/08/owncloud_logo.png",  // optional
  }, // etc
 ]
}
```

**Do not forget to implement [CORS](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS) in your API, otherwise the request will fail!**