## Recursive chunking

`RecursiveChunker` works well as a general default. It tries paragraph breaks,
line breaks, sentence endings, and spaces before falling back to a hard
character split.

```python
from treechunk import RecursiveChunker

chunks = RecursiveChunker(max_chars=500).chunk(document)
```

Its metadata contains:

```python
{"strategy": "recursive", "index": 0}
```
