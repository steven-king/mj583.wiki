## Web Scraping
A programmatic way of gathering or extracting data that is presented on a website.

Sometimes call bots, spiders or scrapers.

It looks and might feel like hacking so we must follow an ethical standard.

### Ethics 
**Is the data considered public or private?**
What if it is on a government website?

Can you copy and paste the information?

What about personal data?

The difference between data scraping and hacking is also about the rule of law. Are you breaking a law to gather or publish the data?

> If the public can't access it, you should not try.


### Robots.txt
http://domain.com/robots.txt
Does the site allow it to be scrapped

[How to Read and Respect Robots.txt](https://www.promptcloud.com/blog/how-to-read-and-respect-robots-file)

User agent is the browser

**Everything blocked**
```
User-agent: *

Disallow: /
```

**Access to some pages**
```User-agent: *

Disallow: /folder/

User-agent: *

Disallow: /file.html```


Considerations
[Poynter on Gun Map](http://mediashift.org/2013/02/where-the-journal-news-went-wrong-in-mapping-gun-owners053/)