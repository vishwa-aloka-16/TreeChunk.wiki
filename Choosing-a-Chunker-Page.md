# Chunkers

## Choosing a chunker

| Chunker | Use it for | Limit |
| --- | --- | --- |
| `RecursiveChunker` | General-purpose plain text | Characters |
| `SemanticChunker` | Sentence-aware plain text | Characters |
| `SectionChunker` | Markdown and outline-style documents | Characters or words |
| `DialogueChunker` | Transcripts and structured chat messages | Speaker turns |
| `CorrespondenceChunker` | Mixed email and letter content | Characters or words |
| `MailChunker` | Email messages and threads | Characters or words |
| `LetterChunker` | Traditional letters | Characters or words |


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

## Sentence-aware chunking

`SemanticChunker` groups complete sentences when they fit within the character
limit. A sentence longer than the configured limit is split to keep every
chunk within that limit.

```python
from treechunk import SemanticChunker

chunks = SemanticChunker(max_chars=500).chunk(article)
```

Its metadata contains the `semantic` strategy name and the zero-based chunk
`index`.

## Section chunking

`SectionChunker` creates chunks around document headings. It recognizes
Markdown headings and common outline markers, including numeric, alphabetic,
Roman numeral, and dotted forms.

```python
from treechunk import SectionChunker

document = """# Introduction
Opening text.

## Details
More information.

2.1 Examples
Example text.
"""

chunks = SectionChunker(max_chars=500).chunk(document)
```

Use either a character limit or a word limit:

```python
character_chunks = SectionChunker(max_chars=500).chunk(document)
word_chunks = SectionChunker(max_words=100).chunk(document)
```

Only one size limit can be supplied. If neither is supplied, the default is
`max_chars=1000`. Oversized sections are divided into multiple chunks while
retaining their section metadata.

Section metadata includes:

- `section_title`, `section_level`, `section_marker`, and `heading_style`
- `section_index` for the source section
- `part_index` and `part_count` when a section is split
- `index` for the position in the complete result

### Custom heading formats

Pass detector functions when a document uses a different heading format. A
detector receives one line and returns either a `Heading` or `None`.

```python
from treechunk import Heading, SectionChunker


def detect_named_section(line: str) -> Heading | None:
    prefix = "SECTION: "
    if line.startswith(prefix):
        return Heading(
            title=line.removeprefix(prefix),
            level=1,
            marker="SECTION",
            style="named",
        )
    return None


chunks = SectionChunker(
    max_words=100,
    detectors=[detect_named_section],
).chunk(document)
```

Providing `detectors` replaces the built-in detectors. Include
`detect_markdown_heading` or `detect_outline_heading` in the list if both
custom and built-in formats should be recognized.

## Dialogue chunking

`DialogueChunker` recognizes `Speaker: message` and timestamped transcript
lines, preserves multiline turns, and groups complete turns together.

```python
from treechunk import DialogueChunker

transcript = """[00:10] Alice: Welcome to the call.
I will begin with a short update.
Bob: Sounds good.
Alice: Here are the details.
"""

chunks = DialogueChunker(max_turns=2).chunk(transcript)
```

Use `overlap_turns` to repeat context from the previous chunk. It must be
smaller than `max_turns`.

```python
chunks = DialogueChunker(
    max_turns=4,
    overlap_turns=1,
).chunk(transcript)
```

Text before the first recognized speaker is kept under the speaker name
`"unknown"`. Set `unknown_speaker` to use another label.

Dialogue metadata includes the start and end turn indexes, turn count, unique
speakers, speaker order, and whether the chunk overlaps the previous one.

### Structured messages

Use `chunk_messages()` when messages already have separate speaker and content
fields. This avoids parsing speaker prefixes from text.

```python
from treechunk import DialogueChunker

messages = [
    {"role": "user", "content": "Can you help me?"},
    {"role": "assistant", "content": "Of course."},
]

chunks = DialogueChunker(max_turns=5).chunk_messages(messages)
```

For different field names, set `speaker_key` and `text_key`:

```python
messages = [
    {"author": "Alice", "message": "Hello"},
    {"author": "Bob", "message": "Hi"},
]

chunks = DialogueChunker().chunk_messages(
    messages,
    speaker_key="author",
    text_key="message",
)
```

### Custom speaker formats

A custom detector receives one line and returns a `SpeakerMatch` or `None`.

```python
from treechunk import DialogueChunker, SpeakerMatch


def detect_arrow_speaker(line: str) -> SpeakerMatch | None:
    if " -> " not in line:
        return None
    speaker, message = line.split(" -> ", maxsplit=1)
    return SpeakerMatch(speaker=speaker, text=message)


chunks = DialogueChunker(detectors=[detect_arrow_speaker]).chunk(transcript)
```

Providing `detectors` replaces the built-in detectors. The built-in functions
`detect_timestamped_speaker` and `detect_prefixed_speaker` can be included when
multiple formats are needed.

## Email and letter chunking

`CorrespondenceChunker` handles both email and traditional letter content.
`MailChunker` and `LetterChunker` provide focused names with the same behavior
and identify their respective strategy in metadata.

```python
from treechunk import CorrespondenceChunker, LetterChunker, MailChunker

mixed_chunks = CorrespondenceChunker(max_words=150).chunk(text)
email_chunks = MailChunker(max_words=150).chunk(email_thread)
letter_chunks = LetterChunker(max_chars=1_000).chunk(letter)
```

Use either `max_chars` or `max_words`; supplying both raises `ValueError`. The
default is `max_chars=1000`.

Email threads are separated at standard forwarded/original-message markers,
reply attribution lines such as `On ... wrote:`, and recognizable header
blocks. The chunker extracts supported headers and detects common greetings and
sign-offs.

Correspondence metadata includes:

- `message_index`, `part_index`, and `part_count`
- `sender`, `recipients`, `subject`, and `date`
- `greeting` and `sign_off`
- a normalized `headers` dictionary

Missing values are returned as `None` or an empty list, as appropriate.