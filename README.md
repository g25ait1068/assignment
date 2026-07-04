**<h3>Sanskrit-to-English Neural Machine Translation</h3>**
We are trying to build a Neural Machine Translation for Sanskrit to English. Since, Sanskrit is low resource and morphologically rich language, it becomes a little difficult to translate.
This assignment uses a classic sequence to sequence model (Seq2Seq) which includes an encoder decoder model with attention being applied on the encoder states. No pretrained model is being used, we have used randomly initialized weights. Although, we have used Bert score library to evaluate the BERT score after the translation process.

The google colab notebook builds an end-to-end NMT pipeline:

1. **Data loading** – Sanskrit-English parallel corpus (loaded from Google Drive in Google Colab).
2. **Preprocessing and Tokenization** – text cleaning, normalization and subword tokenization using **SentencePiece** of both Sanskrit and English sentences.
5. **Model architecture** – GRU-based Encoder-Decoder with an Attention mechanism (Seq2Seq).
6. **Training** – model trained with the Adam optimizer and cross-entropy loss
8. **Evaluation** – translated sentences analyzed with BLEU score and BERTScore.
9. **Submission** – predictions saved to **submission.csv** with **Source_id** and predicted **Sentence_en** columns.

**Model Architecture**

- GRU Encoder 
- Attention 
- GRU Decoder 
- Beam Search Decoding 

**Key hyperparameters:**

Embedding dimension: 256
Hidden dimension: 512 
Number of layers: 1 
Dropout: 0.5
Epochs: 10 
Gradient clip: 1 

**Requirements
```
torch
numpy
pandas
sentencepiece
nltk
bert-score
matplotlib
gdown
```

Install with:
```bash
pip install torch numpy pandas sentencepiece nltk bert-score matplotlib gdown
```

**Usage**

This notebook is designed to run in Google Colab :

1. Open the notebook in Google Colab.
2. Mount your Google Drive as the dataset is expected to be stored in the drive.
3. Update the dataset paths/file names to match your Drive structure.
4. Run all cells in order.

