# Weight Tying in Language Models

Data-backed analysis of weight tying: when and why LLMs share embeddings.

## Blog

Read the full write-up on Medium: [Weight Tying in Language Models: When and Why LLMs Share Embeddings](https://medium.com/@vishal09vns/weight-tying-in-language-models-when-and-why-llms-share-embeddings-7f5f5376c625)

## What's here

- **[analysis.ipynb](analysis.ipynb)** - Jupyter notebook with all code, plots, and narrative
- **[figures/](figures/)** - Generated charts

## Analyses

1. Parameter savings across 19 models (70M to 8B)
2. Model survey of 34 LLMs (2017-2026)
3. Embedding vs lm_head cosine similarity
4. Anisotropy comparison
5. SVD rank analysis
6. Logit lens layer-wise analysis
7. Token frequency stratification

## References

1. Press & Wolf (2017). [Using the Output Embedding to Improve Language Models](https://aclanthology.org/E17-2025/). EACL.
2. Inan, Khosravi & Socher (2017). [Tying Word Vectors and Word Classifiers](https://arxiv.org/abs/1611.01462). ICLR.
3. Chung, Fevry & Tsai (2020). [Rethinking Embedding Coupling in Pre-trained Language Models](https://arxiv.org/abs/2010.12821).
4. Belrose et al. (2023). [Eliciting Latent Predictions from Transformers with the Tuned Lens](https://arxiv.org/abs/2303.08112).
5. Bertolotti & Cazzola (2024). [By Tying Embeddings You Are Assuming the Distributional Hypothesis](https://proceedings.mlr.press/v235/bertolotti24a.html). ICML.
6. Machina & Mercer (2024). [Anisotropy is Not Inherent to Transformers](https://aclanthology.org/2024.naacl-long.274/). NAACL.
7. Gu et al. (2026). [Rethinking Weight Tying: Pseudo-Inverse Tying for Stable LM Training and Updates](https://arxiv.org/abs/2602.04556).
8. Lopardo, Harish, Arnett & Gupta (2026). [Weight Tying Biases Token Embeddings Towards the Output Space](https://arxiv.org/abs/2603.26663).

## Setup

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Then open `analysis.ipynb` and run all cells.

## License

MIT
