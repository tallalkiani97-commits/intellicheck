# IntelliCheck

An explainable document-similarity baseline for content comparison and plagiarism-review workflows.

## Case study

**Problem:** A similarity score should support human review rather than pretend to make an academic-integrity decision on its own.

**Approach:** IntelliCheck normalizes each input into a token set, computes Jaccard overlap, and compares the original strings with `SequenceMatcher`. The two scores remain separate so a reviewer can see vocabulary overlap and character-level similarity.

**Result:** The project is dependency-free, easy to audit, and ready for extensions such as highlighted matching spans, semantic embeddings, and batch reports.

## How it works

```text
text A + text B → normalized tokens → Jaccard score
                 └────────────────→ sequence score
```

## What is implemented

- Case- and punctuation-tolerant token extraction.
- Jaccard vocabulary-overlap score.
- Character-sequence similarity score.
- Dependency-free Python demo with sample inputs.
- Clear separation between scoring and human interpretation.

## Run it

```bash
python3 app.py
```

## Engineering decisions

- **Two signals instead of one:** vocabulary overlap and sequence similarity answer different questions.
- **No opaque dependency:** the baseline can be inspected and tested with the standard library.
- **Human review stays in the loop:** a high score is evidence for review, not proof of misconduct.

## Limitations and next steps

The baseline does not understand paraphrases, citations, common phrases, or document structure. Next steps include semantic embeddings, highlighted spans, folder-level batch analysis, and exportable audit reports.

## Stack

Python 3 · standard library · NLP fundamentals

## Author

Built by **Kiani Tallal**.
