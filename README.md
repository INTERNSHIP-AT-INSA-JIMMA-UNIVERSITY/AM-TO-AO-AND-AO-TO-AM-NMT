# Bidirectional Amharic ↔ Afaan Oromo Translation (Version 2)

One Transformer model that translates in both directions:
Amharic → Afaan Oromo and Afaan Oromo → Amharic.

**Live website:** https://bidirectional-amharic-afaan-oromo-v.vercel.app

## What we did
1. Prepared parallel sentence pairs: 189,074 training, 23,664 validation, 23,687 test.
2. Trained the model on Kaggle. Training stopped early at epoch 37.
3. Chose epoch 30, which had the lowest validation loss (2.902).
4. Evaluated it on the full test set.
5. Built a web page and API with FastAPI and deployed them on Vercel.

## Test results (epoch 30)
Full test set: 47,374 examples, 23,687 in each direction.

| Direction | BLEU | chrF |
|---|---:|---:|
| Amharic → Afaan Oromo | 29.21 | 59.50 |
| Afaan Oromo → Amharic | 22.85 | 44.27 |

## Validation results (epoch 30)
2,000 examples, used to follow progress during training.

| Direction | BLEU | chrF |
|---|---:|---:|
| Amharic → Afaan Oromo | 31.56 | 60.89 |
| Afaan Oromo → Amharic | 22.54 | 43.44 |

## Project structure
| Folder | Contents |
|---|---|
| `src/` | Model, training, evaluation and translation code |
| `scripts/` | Data preparation, analysis and plotting |
| `data/` | Datasets and analysis reports |
| `tokenizer/` | SentencePiece tokenizer |
| `database/` | Database setup script |
| `evaluation/` | Scores and translations |
| `api/` | Local API and web page |
| `web/` | Website version deployed on Vercel |

## Model
https://huggingface.co/Hunde123INSA/BIDIRECTIONAL_SECOND_80

## Rebuild the website folder
Put `best_transformer.pt` in `checkpoints/second_80/`, then run:

    python make_web.py

## Limitations
This is a research model. Translations can be wrong, especially from
Afaan Oromo to Amharic, so check important text with a fluent speaker.