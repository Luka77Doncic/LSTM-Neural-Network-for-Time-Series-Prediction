# AGENTS.md

## Cursor Cloud specific instructions

### Project overview
LSTM Neural Network for Time Series Prediction using Keras/TensorFlow. A single Python application (`run.py`) that trains an LSTM model on CSV data (S&P 500 or sine wave) and plots predictions. See `README.md` for details.

### Python version
The project requires **Python 3.11** (installed via deadsnakes PPA). The system Python 3.12 is incompatible with TensorFlow 2.15. The virtual environment lives at `/workspace/venv` and uses Python 3.11.

### Running the application
```bash
source /workspace/venv/bin/activate
MPLBACKEND=Agg python run.py
```
- `MPLBACKEND=Agg` is required in headless environments to avoid display errors from matplotlib's `plt.show()`.
- Training config is in `config.json` (epochs, batch size, dataset, model layers).
- Trained models are saved to `saved_models/`.

### Key compatibility notes
- `requirements.txt` pins ancient versions (TensorFlow 1.10, Keras 2.2.2, etc.) that do not install on modern Python. The venv uses updated compatible versions: TensorFlow 2.15.1, Keras 2.15.0, NumPy 1.26.4, Pandas 2.x, Matplotlib 3.x.
- TensorFlow 2.15 is the last version that ships Keras 2.x (which supports `model.fit_generator()` used by the codebase). Do not upgrade to TF 2.16+ without refactoring `fit_generator` → `fit` calls.
- CUDA/GPU warnings in stderr are expected and harmless; training runs on CPU.

### No lint or automated tests
This project has no linter configuration, test framework, or automated test suite.
