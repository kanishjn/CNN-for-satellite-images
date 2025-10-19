# CNN Project

A small convolutional neural network (CNN) project using TensorFlow, with a runnable Jupyter notebook for exploration and training.

## Purpose

This repository contains a TensorFlow-based CNN experiment. The primary entry point is the `main.ipynb` notebook for data exploration, training, and quick inference.

## Assumptions
- The project uses Python 3.11 (a `tf_env/` virtual environment is included).
- Dependencies are listed in `requirements.txt`.
- Data is not included in this repository; place datasets in a `data/` directory or point the notebook to your dataset location.

## Requirements
- macOS (as the current environment shows)
- Python 3.8+ (3.11 recommended)
- pip
- A virtual environment (one is provided at `tf_env/`) or use your own

## Quick start

Activate the included virtual environment and install dependencies (zsh):

```bash
source tf_env/bin/activate
pip install -r requirements.txt
```

Start Jupyter and open the notebook:

```bash
jupyter notebook main.ipynb
# or
jupyter lab
```

Open `main.ipynb` and follow the notebook cells for data preprocessing, model definition, training, and evaluation.

## Project layout

- `main.ipynb` — Primary notebook: exploration, training loop, evaluation, and sample inference.
- `requirements.txt` — Python dependencies.

(Optional) Add these if you create them:
- `models/` — Saved model checkpoints.
- `scripts/` — Helper scripts for training or evaluation outside the notebook.

## Typical workflow
1. Prepare data in `data/` or update paths inside `main.ipynb`.
2. Install dependencies and activate the environment.
3. Run notebook cells to preprocess, train, and evaluate.
4. Save trained models to `models/` for later inference.

## GPU / performance notes
- If you have a GPU and want to use it, install the appropriate GPU build of TensorFlow and CUDA/cuDNN matching your macOS/hardware. Recent macOS systems often use the CPU or Apple ML Compute; check TensorFlow macOS installation docs.

## Troubleshooting
- "Module not found" after activating venv: ensure `pip install -r requirements.txt` completed without errors.
- Jupyter kernel mismatch: in the notebook UI, select the kernel pointing to `tf_env` (or the Python executable used to install the requirements).
- Memory / OOM during training: reduce batch size or use smaller model.

## Next steps / suggestions
- Add a small `train.py` and `evaluate.py` for CLI runs.
- Add automated tests for data loaders and model serialization.
- Add a `models/` folder and save checkpoints in a consistent format (e.g., TensorFlow SavedModel).

## License & contact
Choose a license (e.g., MIT) and add a `LICENSE` file if you plan to open-source the project.

If you want, I can:
- Add a `train.py` script and a basic CLI.
- Create a `models/` folder and update the notebook to save checkpoints there.


