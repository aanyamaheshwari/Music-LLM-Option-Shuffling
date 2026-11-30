# Music-LLM-Option-Shuffling

This repository contains the code for the option-shuffling experiments conducted as part of our research on uncertainty quantification in music question-answering models.

## Overview

Multiple-choice question-answering models may be sensitive to the order in which answer options are presented. In this experiment, we investigate how changing the ordering of answer choices affects the predictions of TinyMU on questions from the MuchoMusic Dataset.

We systematically evaluate different permutations of the four answer options (A, B, C and D), using the same underlying audio and question. This allows us to examine whether the model's predictions change when the semantic answer choices remain identical but their assigned labels and positions are rearranged.

The experiment considers all **24 possible permutations** of four answer choices.

## Experimental Setup

- **Model:** TinyMU
- **Dataset:** MuChoMusic
- **Split:** Test
- **Number of answer options:** 4
- **Number of permutations:** 24

For each question, the experiment:

1. Extracts the original four answer choices.
2. Generates a permutation of the answer options.
3. Reconstructs the multiple-choice question using the new A/B/C/D labels.
4. Runs TinyMU on the original audio and modified question.
5. Extracts the model's logits for the four answer labels.
6. Maps the predictions back to the original answer-option ordering to enable comparison across permutations.

The resulting predictions can then be used to evaluate the model's sensitivity to answer-option ordering and to investigate the effect of combining predictions across different permutations.

## Repository Structure

```text
music-llm-option-shuffling/
│
├── README.md
├── option_shuffling.ipynb
└── requirements.txt
```

## Requirements

The experiment was developed using Python and Google Colab.

The main dependencies include:

- PyTorch
- Transformers
- NumPy
- Pandas
- Librosa
- SoundFile
- Datasets
- SciPy
- PyYAML

The exact package versions used for the experiments are provided in `requirements.txt`.

## Setup

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/music-llm-option-shuffling.git
cd music-llm-option-shuffling
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Obtain the required model and dataset

Download or access the TinyMU model and its required checkpoints following the instructions provided by the original model repository.

The MuChoMusic dataset is available through Hugging Face:

https://huggingface.co/datasets/lmms-lab/muchomusic

The model checkpoints and dataset are not redistributed in this repository. Please refer to their original sources and follow their respective usage and licensing conditions.

### 4. Run the experiment

Open `option_shuffling.ipynb` in Google Colab or Jupyter Notebook and follow the cells in order.

Ensure that the TinyMU checkpoint paths and dataset access are configured correctly before running the experiment.

## Reproducibility

The notebook contains the implementation of the option-shuffling procedure and the associated evaluation.

For each permutation, the same underlying audio-question pair is retained while the ordering of the answer choices is changed. Predictions are mapped back to the original option identities before comparisons are made.

Results may vary depending on the execution environment, model configuration and software versions.

## Citation

If you use this code in your research, please cite our paper:

> [INSERT FULL PAPER CITATION HERE]

## Acknowledgements

We acknowledge the authors of TinyMU and MuChoMusic for making their model and dataset available for research.

## Contact

For questions about the implementation or experiment, please contact the authors through the details provided in the accompanying paper.
