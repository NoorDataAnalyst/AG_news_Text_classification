# NewsDesk: AG News multiclass classification
Classes: World, Sports, Business, Sci/Tech.

## Run (internet needed for setup and data)
    pip install -r requirements.txt
    python -m spacy download en_core_web_sm
    python nlp_demo.py       # Tasks 1-3
    python train.py          # Tasks 4-5 (close the chart window to continue)
    streamlit run app.py     # Task 6, after train.py

The notebook AG_News_NLP.ipynb has the same project for Jupyter or Colab.

## Examples for the app (one per line)
    Stocks fell as oil prices climbed to a record high.
    The champions won the final after extra time.
    Researchers released a faster computer chip.
    Leaders met to discuss a ceasefire agreement.

## Viva notes
- Stemming cuts suffixes; lemmatization returns dictionary forms. The model uses lemmas.
- BoW counts words; TF-IDF gives less weight to words common across documents.
- NER uses the original text because capital letters help.
- Macro-F1 is the average F1 with every class counted equally.
- The model is chosen by cross-validation; the test set is only for the final score.

## Limitations
English only, four classes, trained on a balanced sample of 40,000 older news articles.
