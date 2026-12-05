# Generative AI: a Mini GPT for Text Generation (Assignment 13)

**Student:** NGOUADJIO Jospin

This project builds a small **GPT-style model** (a decoder-only transformer) with TensorFlow/Keras and trains it to generate text in the style of *Alice's Adventures in Wonderland* (Lewis Carroll, Project Gutenberg). Then it uses the model in a small content creation tool that writes story openings.

## Files

| File | Description |
|------|-------------|
| `Assignment_13_Generative_AI_GPT_NGOUADJIO_Jospin.ipynb` | Colab notebook with all the code, outputs and plots |
| `README.md` | This file |

## What the notebook does

1. **Dataset:** downloads the book from Project Gutenberg, removes the header and the licence, cleans the text and shows word and letter frequencies.
2. **Tokenization:** character-level tokens (each character is converted to an integer id).
3. **Model:** a mini GPT with token and position embeddings, 3 transformer blocks (masked multi-head self-attention with 4 heads, feed-forward layers, residual connections and layer normalization) and a final layer that gives the probability of the next character.
4. **Training:** the model reads 100 characters and learns to predict the next character at every position (cross-entropy loss, Adam optimizer, early stopping). Training curves and perplexity are shown.
5. **Generation:** text is generated one character at a time with temperature and top-k sampling, with a plot of the next-character probabilities and a comparison of temperatures.
6. **Application:** a "story starter" tool that writes several versions of a story opening from a title and a prompt.

## How to run

1. Open the notebook in Google Colab.
2. Select a GPU: **Runtime > Change runtime type > T4 GPU** (the CPU also works but training is slower).
3. Click **Runtime > Run all**. The book is downloaded automatically from Project Gutenberg.

To run it on your computer:

```bash
git clone https://github.com/tingouadjiojospin-bit/colab-git-assignment13-nj.git
cd colab-git-assignment13-nj
pip install tensorflow pandas numpy matplotlib seaborn jupyter
jupyter notebook
```

## Dataset

*Alice's Adventures in Wonderland* by Lewis Carroll, Project Gutenberg eBook #11: https://www.gutenberg.org/ebooks/11 (public domain).
