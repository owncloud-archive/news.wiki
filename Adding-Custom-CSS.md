If Article Enhancers are being used, the extracted HTML from a page often misses appropriate styling. News 3.001  allows you to define custom CSS classes for feeds. The CSS is being read from **css/custom.css**. Each article gets a CSS class which is constructed in the following way:

* Take the URL from the \<link> attribute (e.g.: \<link>https://www.google.de/path?my=query\</link>)
* Extract the Domain from the URL (e.g.: www.google.de)
* Strip the leading **www.** (e.g.: google.de)
* Replace all . with - (e.g.: google-de)
* Prepend **custom-** (e.g.: custom-google-de)

