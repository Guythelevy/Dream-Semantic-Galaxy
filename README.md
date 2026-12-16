# 🌌 Dream Semantic Galaxy

Dream Semantic Galaxy is an NLP and Machine Learning research project that explores latent semantic dimensions in over 30,000 dream narratives.

The project combines dimensionality reduction, interactive 3D visualization, and Large Language Model (LLM) evaluation to investigate whether meaningful semantic patterns can be extracted from unstructured dream narratives.

## Key Features

- **Text Representation:** TF-IDF and Word2Vec.
- **Dimensionality Reduction:** SVD, PCA, and Varimax rotation.
- **Semantic Interpretation:** LLM-assisted labeling of latent dimensions.
- **Interactive Visualization:** A 3D environment for exploring the dream space.
- **Recognition Game:** An odd-one-out experiment for evaluating semantic distinctions.
- **Statistical Evaluation:** Axis stability, inter-model agreement, and hypothesis testing.

## Research Results

The research included 1,180 experimental judgments across ChatGPT, Claude, and Gemini.

| Experiment | Agreement |
|---|---:|
| LLM-as-a-Judge | 78.10% |
| Blind Recognition | 60.33% |
| Label-Guided Recognition | 71.00% |

The results provide preliminary evidence that selected latent dimensions capture interpretable textual distinctions and that semantic labels can improve recognition performance, although their effectiveness varies across models.

## Technologies

Python · NumPy · Pandas · Scikit-learn · Gensim · SciPy · JavaScript · Large Language Models

## Limitations

The research evaluates computational semantic interpretability rather than psychological validity. Human-based validation and full verification of the 3D visualization's numerical integration remain future work.

## Authors

Guy Levy & Jesse Briggs

Department of Computer Science, Ariel University

**Supervisor:** Ayal Klein
