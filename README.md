# EigenOrbit Academy: hands-on labs

Jupyter notebooks for the practical lessons of the [EigenOrbit Academy](https://academy.eigenorbit.com) course on quantum computing. Every lab runs on [eigenkit](https://docs.kit.eigenorbit.com): simulator first, then an optional small run on a quantum processor through [EigenOrbit Router](https://router.eigenorbit.com).

| Lesson | Notebook |
|--------|----------|
| 26 Practice: Choosing Where to Run a Quantum Algorithm | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eigenorbit/public-academy-labs/blob/main/notebooks/26-choosing-where-to-run.ipynb) `26-choosing-where-to-run.ipynb` |
| 46 Lab: Quantum Kernel Classifier | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eigenorbit/public-academy-labs/blob/main/notebooks/46-quantum-kernel-classifier.ipynb) `46-quantum-kernel-classifier.ipynb` |
| 47 Lab: Hybrid Quantum Neural Network | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eigenorbit/public-academy-labs/blob/main/notebooks/47-hybrid-quantum-neural-network.ipynb) `47-hybrid-quantum-neural-network.ipynb` |
| 48 Lab: Quantum Reservoir Computing for Time Series | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/eigenorbit/public-academy-labs/blob/main/notebooks/48-quantum-reservoir-computing.ipynb) `48-quantum-reservoir-computing.ipynb` |

Each lab has a notebook with worked examples and exercises (⭐ core, ⭐⭐ if you have time): the examples are complete, the exercises are yours to write. Each lab names one result to enter on its lesson page in Academy.

## Running the labs

Locally, in Python 3.13, with the exact versions the labs were made with:

```bash
pip install -r requirements.txt
jupyter lab
```

In Google Colab, open a notebook with the badge above, run this in the first cell and restart the session when it finishes:

```
!pip install -q -r https://raw.githubusercontent.com/eigenorbit/public-academy-labs/main/requirements.txt
```

Labs 47 and 48 download their data from the UCI Machine Learning Repository on first run and check it by SHA-256. The last part of each lab runs on a real quantum computer through [EigenOrbit Router](https://router.eigenorbit.com). It is optional and off by default. Your EigenOrbit Academy account is also your Router account and already has free welcome credits, $5, or $20 with an academic email: sign in, create an API key and set it as `EIGENORBIT_ROUTER_API_KEY`. Without a key, the notebooks use a fake device.

With these versions you get the same numbers as the course, apart from times. The depth of a transpiled circuit, and the trained LSTM and correction models, can differ slightly from one computer to another.

## License

Apache License 2.0, the same as eigenkit. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
