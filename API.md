**Note**: The API does not work without https://github.com/owncloud/core/pull/3216

The News app uses the [OCS API](http://www.freedesktop.org/wiki/Specifications/open-collaboration-services).

## Authentication & Basics
Because REST is stateless you have to send user and password each time you access the API. Therefore running ownCloud **with SSL is highly recommended** otherwise **everyone in your network can log your credentials**:

    https://user:password@yourowncloud.com/ocs/v1.php/apps/news

The base URL for all calls is:

    https://user:password@yourowncloud.com/ocs/v1.php/apps/news

All defined routes in the Specification are appended to this url. To access all feeds for instance use this url:

    https://user:password@yourowncloud.com/ocs/v1.php/apps/news/feeds

## Output
The output defaults to XML. If you want to get JSON append this to the URL:
    
    ?format=json

Output from the application is wrapped inside a **data** element:

**XML**:
```xml
<?xml version="1.0"?>
<ocs>
 <meta>
  <status>ok</status>
  <statuscode>100</statuscode>
  <message/>
 </meta>
 <data>
   <!-- data here -->
 </data>
</ocs>
```
**JSON**:
```js
{
  "ocs": {
    "meta": {
      "status": "ok",
      "statuscode": 100,
      "message": null
    },
    "data": {
      // data here
    }
  }
}
```

## Statuscodes
The statuscode can be any of the following numbers:

* **100** - successfull
* **409** - conflict error: the object which should be created exists already
* **996** - server error
* **997** - not authorized
* **998** - not found
* **999** - unknown error

**Hint**: This will be changed to HTTP error codes in OCS 2.0
## Specification
* [Generic](Generic)
* [Folders](Folders)
* [Feeds](Feeds)
* [Items](Items)