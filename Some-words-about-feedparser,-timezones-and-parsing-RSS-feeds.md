Had a situation where an RSS feed entry datetime string getting parsed by `feedparser` was getting its DST adjustment made twice (effectively yielding a MDT, rather than PDT).

Micky found the`from email.utils import parsedate` fix, then I was able to fix the `feedparser` call with `datetime.fromtimestamp(time.mktime(entry.published_parsed[:8] + (-1,)))`. The key bit is this: 
`entry.published_parsed[:8] + (-1,)`
which throws out the `tm_isdst=0` of the 9-tuple that `feedparser` returns and subs in a '-1' value for `tm_isdst` that says, "I don't know about the timezone." Then the rest of the python `datetime` internals seem to handle things okay ... 


`django-newswall/newswall/providers/feed.py`:
```python
"""
RSS Feed Provider
=================

Required configuration keys::

    {
    "provider": "newswall.providers.feed",
    "source": "http://twitter.com/statuses/user_timeline/feinheit.rss"
    }
"""
from datetime import datetime
import feedparser
import pytz
import time
from email.utils import parsedate

from newswall.providers.base import ProviderBase

class Provider(ProviderBase):
    def update(self):
        feed = feedparser.parse(self.config['source'])
        
        for entry in feed['entries']:
            if hasattr(entry, 'date_parsed'):
                timestamp = datetime.fromtimestamp(
                    time.mktime(entry.date_parsed))
            elif hasattr(entry, 'published_parsed'):
                timestamp = datetime.fromtimestamp(
                    time.mktime(entry.published_parsed[:8] + (-1,)))
                print '\npost timestamp         : %s, title: %s' % (timestamp, entry.title)
                print 'python parsedate       : %s, title: %s' % (datetime(*(parsedate(entry.published)[:6])), entry.title)
            else:
                timestamp = datetime.now()
            
            timestamp = timestamp.replace(tzinfo=pytz.utc)
            
            self.create_story(
                entry.link,
                title=entry.title,
                body=entry.description,
                timestamp=timestamp,
            )
```
***
**June 20, 2014**:
Most helpful/The New Hotness! [Python - How to get timezone from RSS feed](http://stackoverflow.com/questions/20867795/python-how-to-get-timezone-from-rss-feed)

It's as simple as this:
```python
from dateutil import parser

   ...

                timestamp = parser.parse(entry.published)
```