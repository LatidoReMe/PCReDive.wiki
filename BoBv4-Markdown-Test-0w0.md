__Quick Links:__ [Members]() | [Cards]() | [Events]() | [Items]() | [Area Items]() | [Assets]()

Have a use for some of the data on our site? If so, then maybe our public REST API is just what you need!

### ⚠️ Before you start reading

+ We are currently hosting a beta API on our site, but one day we plan on providing a stable and fully documented API! Until then, any endpoint or field may change without notice.

+ Our beta API is provided for free, so it is liable to go down from time to time. Note that since we provide this service for free, unfortunately, we cannot 100% guarantee its uptime. However, we believe our architecture is reliable enough to be used in a production environment.

+ This document is not kept up-to-date with the current API, so we advise visiting the endpoints and looking them over yourself before use.

Have a use for some of the data on our site? If so, then maybe our public REST API is just what you need!

### How it works

Our API returns JSON objects that are easy to parse and use with your own projects. It also enables CORS, so you can use it with Javascript as well!

While required fields change from object to object, the only constant field across all our endpoints is the ``id`` field. The site is purposely very permissive in that matter, since we might not have all the info or users might not want to fill everything. We recommend implementing our API in a similar fashion for your project to ensure nothing goes wrong in the event of missing data.

### Field types
```
"string":"Sharing Happiness",
"integer":508,
"float":4.5,
"boolean":true,
"array":[2,2.5,3,3.5,4,4.5],
"JSONObjects":{"duration": 5,"percentage": 10},
"None":null,
```

http://bandori.party/about/#contact

For Follow [@magicircles_dev](https://twitter.com/magicircles_dev) for developer updates

