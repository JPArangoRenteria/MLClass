# MLClass

Coursework and projects for **SYSC 4415: Machine Learning** at Carleton University.
The notebooks cover model fundamentals, classification, computer vision, and LLM-based agents.

## Notebooks

| Notebook | Topic |
| --- | --- |
| [`Assignment1_JuanPabloArango_ID101210748 (3).ipynb`](Assignment1_JuanPabloArango_ID101210748%20(3).ipynb) | Gradient calculations and decision-tree classification |
| [`A2V1_JuanPablo_ ArangoRenteria_ID101210748.ipynb`](A2V1_JuanPablo_%20ArangoRenteria_ID101210748.ipynb) | Convolutional neural networks for fire-hydrant detection |
| [`SYSC4415_W25_A3.ipynb`](SYSC4415_W25_A3.ipynb) | Assignment 3 template: LLM agent with tools |
| [`SYSC4415_W25_A3_JuanPabloArango_JackieSmolkin-Lerner.ipynb`](SYSC4415_W25_A3_JuanPabloArango_JackieSmolkin-Lerner.ipynb) | Completed Assignment 3 submission |

## Quick start

Open either notebook directly in Google Colab or use Jupyter locally.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter lab
```

For the Assignment 3 notebooks, set a Groq API key in a local environment before running:

```bash
export GROQ_API_KEY="your-key-here"
```

Never commit API keys or other credentials. Use Colab secrets or a local `.env` file instead.

## Assignment 2 data

The fire-hydrant dataset is referenced from Google Drive and is not stored in this repository.
In Colab, place `FH_detection_dataset.zip` at `MyDrive/FH_detection_dataset.zip`, then run the setup cells.

## Repository layout

- `*.ipynb` - assignment notebooks and submitted solutions
- `README.md` - repository overview and setup
- `requirements.txt` - common Python dependencies for local execution

## Academic integrity

These notebooks document course work. Reuse should follow your institution's academic-integrity and
assignment-collaboration policies.
