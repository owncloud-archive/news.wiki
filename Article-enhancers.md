To write an article enhancer you first need to create a subclass of ArticleEnhancer in **utility/articleenhancer/yourenhancer.php**. 

The Superclass handels all the HTTP requests and expects the following parents in the parent constructor:

* **$purifier**: an instance of HTMLPurifier to prevent XSS from the fetched article
* **$fileFactory**: an instance of the SimplePieFileFactory which allows to create an HTTP request
* **$regexXPathPair**: an associative array containing regex to match the url and the xpath that should be used for it to extract the page
* **$maximumTimeout**: The maximum timeout for a request to the website, defaults to 10 seconds

The following example fetches comics directly from explosm.net:

```php
<?php

namespace OCA\News\Utility\ArticleEnhancer;

use \OCA\News\Utility\SimplePieFileFactory;

class YourEnhancer extends ArticleEnhancer {

	public function __construct(SimplePieFileFactory $fileFactory, $purifier,
	                            $timeout){
		parent::__construct(
			$purifier,
			$fileFactory,
			array(
				'/explosm.net\/comics/' => "//*[@id='maincontent']/div[2]/div",
				'/explosm.net\/show/' => "//*[@id='videoPlayer']/iframe"
			), 
			$timeout
		);
	}


}
```

To hook it up, open **dependencyinjection/dicontainer.php**,

add the namespace on top:
```php
<?php

use \OCA\News\Utility\ArticleEnhancer\YourEnhancer;

```

Then create the enhancer factory method and hook it up in the enhancer:

```php
<?php
$this['Enhancer'] = $this->share(function($c){
	$enhancer = new Enhancer();
        // first parameter is the url of the feed, define this without http(s) and www
        // this will be handled automatically for you
	$enhancer->registerEnhancer('yoururl.com', $c['YourEnhancer']);
	return $enhancer;
});

$this['YourEnhancer'] = $this->share(function($c){
	return new YourEnhancer(
		$c['SimplePieFileFactory'],
		$c['HTMLPurifier'],
		$c['feedFetcherTimeout']
	);
});
```