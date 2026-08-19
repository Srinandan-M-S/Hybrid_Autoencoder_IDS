# Hybrid Autoencoder Intrusion Detection System

An intrusion-detection experiment built with a neural-network autoencoder and an Extra Trees verification model. The project uses CICIDS2017 flow CSV files to distinguish benign traffic from attacks.

## Repository contents

| Path | Description |
| --- | --- |
| `notebooks/hybrid_autoencoder_ids.ipynb` | End-to-end data preparation, baseline autoencoder, hybrid verifier, evaluation, and export workflow. |
| `requirements.txt` | Python packages needed to run the notebook. |

## Getting started

1. Clone this repository and create a virtual environment.
2. Install the dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Download the CICIDS2017 dataset and keep its CSV files in one folder. The dataset is intentionally not included in this repository because it is large.
4. Open `notebooks/hybrid_autoencoder_ids.ipynb` in Jupyter or Google Colab.
5. In the dataset configuration cell, set `dataset_path` (or add its location to `candidate_paths`) to your local CSV folder.
6. Run the notebook from top to bottom.

## Model workflow

1. Clean and scale network-flow features.
2. Train an autoencoder on benign flows.
3. Use reconstruction errors for the baseline anomaly detector.
4. Build autoencoder-derived features and train an Extra Trees verifier.
5. Calibrate a decision threshold, evaluate on held-out data, and save the trained artifacts.

## Notes

- Model outputs (`.keras`, `.pkl`, `.npy`) and datasets are ignored by Git. Store them outside this repository or publish them separately through GitHub Releases if needed.
- The notebook includes optional Google Drive support for Colab. Local Jupyter use only requires setting the dataset path.
- Before reporting results, rerun the notebook with your own dataset location and record the generated metrics.

## License

Add a license before sharing this project publicly if you want to state reuse terms.
