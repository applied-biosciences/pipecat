---
title: "Text Transformations & Utilities"
wiki_page_id: "text-transformations"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [src/pipecat/utils/text/transforms/voice_formatter.py](src/pipecat/utils/text/transforms/voice_formatter.py)
- [src/pipecat/utils/text/transforms/dates.py](src/pipecat/utils/text/transforms/dates.py)
- [src/pipecat/utils/text/transforms/currency.py](src/pipecat/utils/text/transforms/currency.py)
- [src/pipecat/processors/text_transformer.py](src/pipecat/processors/text_transformer.py)
- [src/pipecat/frames/frames.py](src/pipecat/frames/frames.py)
</details>

# Text Transformations & Utilities

Text Transformations & Utilities provide modular components for sanitizing and formatting text within Pipecat pipelines. These utilities convert structured or symbolic text into natural language representations optimized for Text-to-Speech (TTS) engines. 

The core of this system is the `TextTransformer` processor, which applies a sequence of transformation functions to text-bearing frames. Specialized utilities handle specific formatting needs such as converting currency symbols to spoken words, normalizing date formats, and removing characters that cause issues for speech synthesis.

## Text Transformation Architecture

The text transformation system follows a functional pipeline pattern where text is passed through one or more transformation functions. Each function accepts a string and returns a modified string.

### TextTransformer Processor

The `TextTransformer` is a specialized `FrameProcessor` that intercepts text frames and applies a list of transformation functions. It primarily acts on `TextFrame` objects but can also be configured to transform `LLMFullResponseEndFrame` and `LLMFullResponseStartFrame` if they contain text.

```mermaid
flowchart TD
    In[Incoming Frame] --> Check{Is Text Frame?}
    Check -- Yes --> Transform[Apply Transform Functions]
    Transform --> Out[Push Transformed Frame]
    Check -- No --> Push[Push Original Frame]
```

*This diagram shows the data flow within the TextTransformer processor.*

Sources: [src/pipecat/processors/text_transformer.py:12-42](src/pipecat/processors/text_transformer.py#L12-L42)

### Transformation Registry

Pipecat provides several built-in transformation utilities. These are typically implemented as simple functions or classes with a `__call__` method to maintain a standard interface for the `TextTransformer`.

| Utility | Description |
| :--- | :--- |
| `VoiceFormatter` | Removes markdown, symbols, and formatting that disrupt TTS. |
| `date_transformer` | Converts date strings (e.g., MM/DD/YYYY) into spoken word format. |
| `currency_transformer` | Converts currency symbols ($50) into words (fifty dollars). |

Sources: [src/pipecat/utils/text/transforms/voice_formatter.py:10-25](src/pipecat/utils/text/transforms/voice_formatter.py#L10-L25), [src/pipecat/utils/text/transforms/dates.py:10-15](src/pipecat/utils/text/transforms/dates.py#L10-L15), [src/pipecat/utils/text/transforms/currency.py:10-15](src/pipecat/utils/text/transforms/currency.py#L10-L15)

## Specialized Utilities

### Voice Formatter

The `VoiceFormatter` prepares text for natural speech synthesis. It identifies and removes characters that do not correspond to spoken sounds or that might confuse specific TTS engines.

Key behaviors of the `VoiceFormatter`:
- Removes specific markdown markers like asterisks (`*`) used for emphasis.
- Strips hashtags (`#`) and other non-spoken symbols.
- Normalizes whitespace to ensure smooth delivery.

Sources: [src/pipecat/utils/text/transforms/voice_formatter.py:10-38](src/pipecat/utils/text/transforms/voice_formatter.py#L10-L38)

### Currency Transformation

The `currency_transformer` uses regular expressions to find currency patterns and converts them into verbal equivalents. It handles various symbols and ensures the placement of the "dollars" or "cents" words matches natural speech patterns.

```python
# Example of internal regex matching for currency
# Matches symbols like $, £, € followed by numbers
# Sources: [src/pipecat/utils/text/transforms/currency.py:10-30](src/pipecat/utils/text/transforms/currency.py#L10-L30)
```

### Date Normalization

The `date_transformer` processes numerical date formats to prevent TTS engines from reading them as fractions or sequences of individual numbers. It expands dates into full month names and ordinal numbers where applicable.

Sources: [src/pipecat/utils/text/transforms/dates.py:10-35](src/pipecat/utils/text/transforms/dates.py#L10-L35)

## Integration in Pipelines

You integrate these utilities by passing them to the `TextTransformer` constructor. The order of functions in the list determines the order of application.

```mermaid
sequenceDiagram
    participant P as Pipeline
    participant TT as TextTransformer
    participant VF as VoiceFormatter
    participant CT as CurrencyTransformer

    P->>TT: TextFrame("$50.00 today")
    activate TT
    TT->>CT: "$50.00 today"
    CT-->>TT: "fifty dollars today"
    TT->>VF: "fifty dollars today"
    VF-->>TT: "fifty dollars today"
    TT->>P: TextFrame("fifty dollars today")
    deactivate TT
```

*Sequence diagram demonstrating a multi-stage text transformation.*

Sources: [src/pipecat/processors/text_transformer.py:15-30](src/pipecat/processors/text_transformer.py#L15-L30)

## Configuration Parameters

The `TextTransformer` allows configuration of which frame types are targeted for transformation.

| Parameter | Type | Default | Description |
| :--- | :--- | :--- | :--- |
| `functions` | `List[Callable]` | Required | List of transformation functions to apply. |
| `transform_end_frames` | `bool` | `False` | Whether to transform text in `LLMFullResponseEndFrame`. |
| `transform_start_frames` | `bool` | `False` | Whether to transform text in `LLMFullResponseStartFrame`. |

Sources: [src/pipecat/processors/text_transformer.py:18-25](src/pipecat/processors/text_transformer.py#L18-L25)

## Summary

Text Transformations & Utilities ensure that AI-generated text is suitable for voice synthesis. By centralizing these operations in the `TextTransformer` and providing specialized formatters for currency, dates, and symbols, Pipecat improves the clarity and naturalness of conversational agents. These utilities prevent TTS engines from misinterpreting symbols and markdown, leading to a more human-like user experience.
