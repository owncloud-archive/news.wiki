**WARNING**: This is still a draft, discussion in [#105](https://github.com/owncloud/news/issues/105)

The News app uses the [OCS API](http://www.freedesktop.org/wiki/Specifications/open-collaboration-services). The output defaults to XML. If you want to get JSON append this to the URL:
    
    ?format=json

Because REST is stateless you have to send user and password each time you access the API. Therefore running ownCloud **with SSL is highly recommended** otherwise everyone in your network can log your credentials:

    https://user:password@yourowncloud.com/v1/apps/news

## Specification

* [Folders](Folders)
* [Feeds](Feeds)
* [Items](Items)