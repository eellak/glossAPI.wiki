# Guide to Datasets | Οδηγός στα Δεδομένα

<table>
<thead>
<tr><th>File</th><th>Explanation</th></tr></thead>
<tr><td> dimodis.rda </td><td> Scraped data from Δημώδης Ελληνική Γραμματεία  </td></tr>
<tr><td> gutenberg.rda </td><td> Scraped data from the Greek side of Gutenberg Project  </td></tr>
<tr><td> glc.rda </td><td> Greek Legal Code from Huggingface  </td></tr>
<tr><td> alpaca.rda </td><td> Alpaca instruction finetuning dataset from HuggingFace   </td></tr>
<tr><td> result_sentences.pkl </td><td> Random sample of circa 350K sentences from Bible, Europarl, HNC, GlobalVoices  </td></tr>
</table>

RDA contents are usually R environments.

```R
load("data/dimodis.rda")
ls(dimodis)
str(dimodis$works$ergoes) # reach the actual text data
```
We will fix this interface soon. Suggest your preferred formats in the issues.

PKL files can be used via `pickle.load()`

```python
import pickle

with open("result_sentences.pkl", "rb") as f:
    sentences = pickle.load(f)
```

See the scripts section on how to further use the files.