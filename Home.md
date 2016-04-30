# User Documentation
## Sync Clients
There are numerous sync clients available which interface with the News app's API:
* [Available Clients](https://github.com/owncloud/core/wiki/Apps)

## Subscription URL
By appending **?subscribe_to=SOME_URL** to your News app URL, you can launch the News app with a prefilled URL, e.g.: 

    https://yourdomain.com/owncloud/index.php/apps/news?subscribe_to=https://github.com/owncloud/news/releases

# Admin Documentation
## Updater
The News app provides an [API for parallel feed updates](https://github.com/owncloud/news/wiki/Updater-1.2) which is very similar to system and web cron. The following implementations exist:
* [ownCloud News Updater in Python](https://github.com/owncloud/news-updater)

## Explore feeds section
The News app uses a JSON format to display the feeds in the explore feed section:
* [Add feeds to the default News explore page](wiki/Explore-Feed-Section)
* [How to provide an explore service](wiki/How-to-write-an-explore-service) The URL can be changed in the admin page to use a custom service to show feed recommendations

# Developer Documentation

## Plugins 
The News app provides a plugin interface for developers, see [How to write plugins](https://github.com/owncloud/news/tree/master/docs/developer/plugins)

Existing plugins include:
* [Share an article via Mail](https://github.com/cosenal/mailsharenewsplugin) by [Alessandro Cosentino](https://github.com/cosenal/)

Requested plugins include:
Hints and descriptions how on how to implement it are included. If you need further help, feel free to ask!
* [Bookmark an article](wiki/bookmarks-plugin): Create a button that allows you to bookmark articles in the bookmarks app
* [Delete content of inactive users](wiki/delete-feeds-of-inactive-users): On bigger hosted installations it might be useful to clean up the database by removing content of inactive users
* [Open all unread articles shortcut](wiki/open-all-unread-articles-shortcut): This might be interesting for feeds that contain images and you just want to open all of them. 

## News API Documentation
* [News app v1.2 API documentation](wiki/API-1.2)
* [News app v2 API documentation](https://github.com/owncloud/news/tree/master/docs/developer/external-api-v2) (draft phase)

The following libraries can be used to use the News app API easily:
* **Node.js**: 
 * [oc-news-js](https://github.com/icewind1991/oc-news-js)

## Article enhancers
This enables you to directly extract the article from the html page. Useful to enhance feeds that only provide a link to the article content by fetching the article content directly from the page
* [Writing article enhancers](https://github.com/fguillot/picoFeed/blob/master/docs/grabber.markdown)
* [Adding Custom CSS](wiki/Adding-Custom-CSS)

**If you've written your own, please consider sending a pull request!**