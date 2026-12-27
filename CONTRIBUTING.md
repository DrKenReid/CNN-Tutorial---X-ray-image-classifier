# Contributing to CNN Tutorial — X-ray Image Classifier

Thanks for your interest! Here's how to help.

## Ways to Contribute

- **Report bugs**: Something not running in Colab? Open an issue.
- **Suggest improvements**: Better models, visualizations, or techniques.
- **Fix issues**: Check the [Issues](https://github.com/DrKenReid/CNN-Tutorial---X-ray-image-classifier/issues) tab.
- **Improve docs**: Clarify explanations, fix typos, add examples.

## Setup

This project runs in Google Colab — no local setup required:

1. Open the notebook in Colab via the link in the README
2. Run all cells
3. Make your changes

For local development (advanced): the notebook is written Colab-first — it mounts Google Drive and stores data under `/content/`. The Drive mount cell skips itself outside Colab, but you will need a Kaggle API token (the setup cell prompts for it and stores it at `~/.kaggle/access_token`) and to adjust the dataset and model-save paths before running:

```bash
git clone https://github.com/DrKenReid/CNN-Tutorial---X-ray-image-classifier.git
cd CNN-Tutorial---X-ray-image-classifier
pip install -r requirements.txt notebook
jupyter notebook
```

The model diagram cell also needs [Graphviz](https://graphviz.org/download/); without it the cell prints a note and carries on.

## PR Guidelines

- Keep notebooks clean — restart kernel and run all before committing.
- Clear output cells to keep diffs readable.
- Add markdown cells explaining new sections.
- Don't commit API keys or credentials.
