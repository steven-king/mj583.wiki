## Web Scraping
A programmatic way of gathering or extracting data that is presented on a website.

Sometimes call bots, spiders or scrapers.

It looks and might feel like hacking so we must follow an ethical standard.

### What is a Spider?
Typically, spiders crawl multiple levels of a site. It finds a link a moves deeper on the page. This is the term Scrapy uses.

## Ethics 
**Is the data considered public or private?**
What if it is on a government website?

Can you copy and paste the information?

What about personal data?

The difference between data scraping and hacking is also about the rule of law. Are you breaking a law to gather or publish the data?

> If the public can't access it, you should not try.


[Best Practices](https://www.promptcloud.com/blog/web-scraping-best-practices)


## Respect Robots.txt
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

Disallow: /file.html 
```

## Read the TOS
How can you use the data they let you scrape.

## Limit your requests
Don't hit the site too often. Be kind and respect the servers. Do you need a weekly, daily or hourly update? Rarely by the minute. 

## Scrape off-peak hours 
Respect the server and scrape overnight or when traffic is less.
Considerations
[Poynter on Gun Map](http://mediashift.org/2013/02/where-the-journal-news-went-wrong-in-mapping-gun-owners053/)


## Issues with Scraping
Sites change and scripts break. Make sure you are not dependent on the script for critical business operations.