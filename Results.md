## Working with results

`Chunk` is a dataclass with two public attributes:

```python
from treechunk import Chunk

chunk = Chunk(
    text="A piece of text",
    metadata={"source": "example.txt"},
)

print(chunk.text)
print(chunk.metadata["source"])
```

Metadata dictionaries are independent for each chunk and can be extended with
application-specific values after chunking:

```python
for chunk in chunks:
    chunk.metadata["document_id"] = "document-123"
```