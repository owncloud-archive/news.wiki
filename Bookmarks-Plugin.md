This should be implemented using a clientside plugin, see https://github.com/owncloud/news/wiki/How-to-write-Plugins#clientside-plugin

After clicking a button it should send a request to the bookmarks app looking like this:

**POST /apps/bookmarks/bookmarks**
```js
{
  "url": article.url,
  "name": article.title
}
```

And animate the button for the following cases:
* Success (200-299)
* Error (400-599)

Error messages should be sent using the ownCloud notification API:
```js
var text = $('<p>').text('error message goes here').html();
OC.Notification.showHtml(text);
```

The Bookmarks app does not expose an API for this yet but there is an open issue:https://github.com/owncloud/bookmarks/issues/215