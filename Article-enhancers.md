To write an article enhancer you first need to create a subclass of ArticleEnhancer in **utility/articleenhancer/yourenhancer.php**. 

The Superclass handels all the HTTP requests and expects the following parents in the parent constructor:

* **$purifier**: an instance of HTMLPurifier to prevent XSS from the fetched article
* **$fileFactory**: an instance of the SimplePieFileFactory which allows to create an HTTP request
* **$articleUrlRegex**: a regex for **preg_match** to tell the enhancer if the article can be enhanced based on its URL.
* **$articleXPath**: An XPath expression to get the desired content from the HTML page. The content will then be turned into a string and will undergo purification to remove XSS vulnerabilities 
* **$maximumTimeout**: The maximum timeout for a request to the website

The following example fetches comics directly from eplosm.net:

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
			'/explosm.net\/comics/', // only match urls with explosm.net/comics
			'//*[@id=\'maincontent\']/div[2]/div', // gets the div with the image
			$timeout
		);
	}

}
```