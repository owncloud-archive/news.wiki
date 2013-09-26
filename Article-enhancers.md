To write an article enhancer open **utility/articleenhancer/enhancers.json**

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