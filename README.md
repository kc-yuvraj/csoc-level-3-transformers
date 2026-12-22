# Transformer from Scratch: Positional Encoding Experiments

An exploration of the Transformer encoder-decoder architecture through a synthetic sequence-reversal task, implemented using PyTorch. Developed as part of COPS Summer of Code (CSOC), IIT (BHU) Varanasi.

## Project Overview

This project involves implementing a Transformer architecture from scratch and investigating the role of positional information in sequence modelling.

Two Transformer variants are implemented and evaluated:

1. **Sinusoidal Positional Encoding:** A standard Transformer encoder-decoder architecture using sinusoidal positional encodings to incorporate sequence position information.

2. **Relative Positional Embeddings:** A modified Transformer architecture replacing standard positional encoding with learned relative positional embeddings in the encoder and decoder self-attention layers.

Both models are trained on a synthetic sequence-reversal task to explore their learning behaviour and compare the two positional information approaches.

## Architecture and Concepts

- Transformer Encoder-Decoder Architecture
- Multi-Head Attention
- Sinusoidal Positional Encoding
- Learned Relative Positional Embeddings
- Encoder and Decoder Layers
- Masked Decoding
- Self-Attention
- Training and Validation Loops
- Loss and Accuracy Tracking

## Experimental Setup

Both models were trained under the following setup:

| Parameter | Value |
|---|---:|
| Training sequences | 30,000 |
| Validation sequences | 10,000 |
| Training epochs | 30 |
| Maximum sequence length | 50 |
| Vocabulary size | 40 |
| Task | Synthetic Sequence Reversal |

## Recorded Results

The following results were recorded during the notebook executions:

| Model | Best Validation Accuracy | Final-Epoch Accuracy |
|---|---:|---:|
| Sinusoidal Positional Encoding | 99.50% (Epoch 27) | 97.52% |
| Relative Positional Embeddings | 87.43% (Epoch 29) | 87.14% |

In these particular experiments, the Transformer with sinusoidal positional encoding achieved higher validation accuracy than the relative positional embedding variant.

**Note:** These results are specific to the recorded synthetic sequence-reversal experiments and should not be interpreted as a general comparison of the two positional encoding approaches.

## Repository Structure

| File | Description |
|---|---|
| `01_transformer_sinusoidal_encoding.ipynb` | Transformer encoder-decoder implementation using sinusoidal positional encoding |
| `02_transformer_relative_positional_embeddings.ipynb` | Modified Transformer using learned relative positional embeddings |
| `project_report.pdf` | Project report documenting the implementation and experiments |

## Tech Stack

- Python
- PyTorch
- Jupyter Notebook

## Running the Project

1. Clone this repository.
2. Install the required dependencies.
3. Open either notebook using Jupyter Notebook.
4. Execute the cells to generate the synthetic sequence data, train the model and evaluate its performance.

## Acknowledgements

Developed as part of COPS Summer of Code (CSOC), organised by COPS, IIT (BHU) Varanasi.
