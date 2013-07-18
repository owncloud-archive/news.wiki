The News app offers a RESTful API

This version is available in the the 1.2 version of the news app which is currently the **newest git version of the News app**
## Authentication & Basics
Because REST is stateless you have to send user and password each time you access the API. Therefore running ownCloud **with SSL is highly recommended** otherwise **everyone in your network can log your credentials**.

The base URL for all calls is:

    https://user:password@yourowncloud.com/index.php/apps/news/api/v1-2/

All defined routes in the Specification are appended to this url. To access all feeds for instance use this url:

    https://user:password@yourowncloud.com/index.php/apps/news/api/v1-2/feeds

## Output
The output defaults to JSON. If you need XML feel free to contact us and contribute, it should not be hard to do.

## Specification
* [Generic](Generic-1.2)
* [Folders](Folders-1.2)
* [Feeds](Feeds-1.2)
* [Items](Items-1.2)