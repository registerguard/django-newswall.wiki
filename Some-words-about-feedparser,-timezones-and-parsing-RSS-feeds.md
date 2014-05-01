Had a situation where an RSS feed entry datetime parsed by `feedparser` was getting its DST adjustment made twice.

Micky found one fix, then I was able to fix the `feedparser` call:

```python
from email.utils import parsedate
```