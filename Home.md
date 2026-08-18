# TreeChunk

TreeChunk is a typed, dependency-free Python library for splitting text while
preserving useful structure. It includes strategies for general text,
sentences, document sections, dialogue, email threads, and letters.

TreeChunk requires Python 3.10 or later.

## Installation

```bash
pip install treechunk
```

## Quick start

Every chunker returns an ordered list of `Chunk` objects. Each chunk contains
the resulting `text` and strategy-specific `metadata`.

```python
from treechunk import RecursiveChunker

text = "TreeChunk splits long text into smaller pieces at natural boundaries."
chunks = RecursiveChunker(max_chars=40).chunk(text)

for chunk in chunks:
    print(chunk.text)
    print(chunk.metadata)
```

All chunkers return an empty list when there is no content to chunk.