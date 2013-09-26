There are various types of enhancers that allow you to replace or fetch from news sites.

## XPathEnhancer
An XPathEnhancer extracts additional content from the website. This is useful for feeds that only ship titles and want you to visit their site to read the content. Keep in mind that for each new article, an HTTP reqeust needs to be made to fetch the page content. This can be very slow. To write an xpath article enhancer open **utility/articleenhancer/xpathenhancers.json**

The file looks like this:

```json
{
	"explosm.net": {
		"%explosm.net/comics%": "//*[@id='maincontent']/div[2]/div/img",
		"%explosm.net/show%": "//*[@id='videoPlayer']/iframe"
	},
	"leasticoulddo.com": {
		"%feedproxy.google.com/~r/LICD%": "//*[@id='comic-img']/a/img | //*[@id='comic-img']/img"
	}
}
```

The first parameter is the full domain of the feed without the protocol (no http, https or www inside the url) and without traling slash. The domain is taken from the **\<link>** attribute in the feed's RSS feed. 

The second level contains pairs of regex and xpath statements. The regex is matched against the article's url that it links to it. The xpath that extracts the interesting pieces from the website. All xpath results are concatenated to a string, relative URLs are fixed and the content is purified.

## RegexEnhancers
A RegexEnhancer is used to replace content of an article with something else. This for instance is useful to replace image thumbnail links with the full picture if the path of the full image is known in advance. No additional HTTP request will be made so this is fast. To write a regex article enhancer open **utility/articleenhancer/regexenhancers.json**

The file looks like this:

```json
{
	"twogag.com": {
		"%(?:www.twogag.com/archives)|(feedproxy.google.com/~r/TwoGuysAndGuy)%": {
			"%http://www.twogag.com/comics-rss/([^.]+)\\.jpg%": "http://www.twogag.com/comics/$1.jpg"
		}
	}
}
```

The first parameter is the full domain of the feed without the protocol (no http, https or www inside the url) and without traling slash. The domain is taken from the **\<link>** attribute in the feed's RSS feed. 

The second level key is the regex that determines, if an article should be enhanced based on its URL. 

The third level contains pairs of regex and replace statements. Those are passed to PHPs [preg_replace](http://php.net/manual/en/function.preg-replace.php) (e.g. preg_replace( **key**, **value**, **body** ))