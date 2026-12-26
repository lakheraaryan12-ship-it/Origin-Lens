# OriginLens

> **Trace the source. Weigh the signals.**

A text analysis model that finds copied content and, in later versions, will estimate whether text is AI-generated.

**Status:** V1 is complete. V2 and V3 are planned and not yet available.

## Versions

| Version | Focus | Status |
|---|---|---|
| V1 | Sentence-level plagiarism check against web pages | ✅ Complete |
| V2 | Document-to-document copy check and AI-generated text detection | 🔜 Planned (next) |
| V3 | Probabilistic detection of "humanized" AI text | 🗓️ Planned |

## V1: Web source matching

V1 compares each sentence of your text with sentences from website URLs that you provide.

```
Your text + URLs
      ↓
Cleaning and sentence splitting
      ↓
TF-IDF vectors
      ↓
Cosine similarity
      ↓
Best match, source URL and score
```

A sentence is marked **Potential Match** only if:

- the similarity score is 0.5 or more,
- the sentence has at least 5 words, and
- both sentences contain the same numbers.

Otherwise it is marked **No Strong Match**.

**Built with:** Python, scikit-learn, NLTK, Beautiful Soup, Requests.

## How to run

1. Open `plagiarism_detector_v1.ipynb` in Google Colab.
2. Add your URLs in cell 5 and your text in cell 7.
3. Choose **Runtime → Restart session and run all**.

## V2: Copy check and AI text detection

- [ ] Compare multiple documents with each other
- [ ] PDF and DOCX support
- [ ] AI text detection: a TF-IDF + logistic regression baseline, then a transformer model
- [ ] Report precision, recall, F1 and false positive rate
- [ ] Simple web app

## V3: Humanized AI text

- [ ] Build a dataset of paraphrased and "humanized" AI text
- [ ] Test V2 on it and study where it fails
- [ ] Calibrated probability scores
- [ ] "Not enough evidence" result for short text

## V1 limitations

- English only. Sentences with non-English letters are skipped.
- It does not understand meaning, word order, negation or heavy paraphrasing.
- Common phrases can produce false matches.
- Very short copies, or copies with changed numbers, can be missed.
- Minus signs are ignored.
- It checks only the URLs you provide, not the whole internet.
- Scores depend on the other sentences being compared.
- It does not read PDF or DOCX files.

A similarity score shows text overlap. It is **not proof** of plagiarism.
