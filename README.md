# SMS Spam Detection: Text Preprocessing & Representation

NLP mini project comparing text preprocessing and representation techniques
(**Bag of Words, TF-IDF** and more) for classifying SMS messages as **spam** or **ham** (legitimate).

## What's inside

| File | What it is |
|---|---|
| `mini.ipynb` | The notebook: preprocessing, Bag of Words, other representations, comparison and discussion |
| `SMSSpamCollection` | Dataset: 5,574 labelled English SMS messages |
| `DATASET_README.txt` | The dataset's original description and citation |

## Run it

```bash
pip install pandas numpy scikit-learn nltk matplotlib jupyter
jupyter notebook mini.ipynb
```

## Dataset

[SMS Spam Collection v.1](https://archive.ics.uci.edu/dataset/228/sms+spam+collection)
by Tiago A. Almeida and José María Gómez Hidalgo (UCI Machine Learning Repository, CC BY 4.0).

## License

Code: [MIT](LICENSE). The dataset keeps its own license (see above).
