# pemilu-multiclass-text-classif

Multiclass text classification of Indonesian-language text related to the general election (pemilu). This is the work done for the qualifying round of Satria Data 2024.

## Contents

| File | Purpose |
| --- | --- |
| `multiclass-text-classification-pemilu.ipynb` | The end-to-end notebook: text preprocessing, model training and evaluation |
| `slang.txt` | Slang-word dictionary used to normalise informal Indonesian text |
| `combined_slang_word.txt` | A combined slang-word list used for the same normalisation step |

## Approach

- Informal Indonesian text is cleaned and normalised with the slang dictionaries in this repository.
- The notebook also checks words against KBBI, the official Indonesian dictionary, as part of preprocessing.
- The cleaned text is then used to train and evaluate a multiclass text classifier in the notebook.

## Tech stack

- Python, Jupyter Notebook
- Natural-language processing for Indonesian text

## Running it

Open `multiclass-text-classification-pemilu.ipynb` in Jupyter, Google Colab or Kaggle and run the cells in order. The slang text files need to be available next to the notebook. The competition dataset itself is not included in this repository.
