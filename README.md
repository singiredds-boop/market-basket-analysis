# Market Basket Analysis

![Python](https://img.shields.io/badge/Python-3.10+-blue?logo=python)
![Category](https://img.shields.io/badge/Category-Classical-ML-green)
![Difficulty](https://img.shields.io/badge/Difficulty-Intermediate-orange)
![Status](https://img.shields.io/badge/Status-Active-brightgreen)

## Overview
Apriori and FP-Growth association rules with lift filtering and product network graphs.

## Tech Stack
mlxtend,pandas,networkx,matplotlib

## Project Structure
```
market-basket-analysis/
├── data/               # Raw & processed datasets
├── notebooks/          # Jupyter exploration notebooks
│   └── exploration.ipynb
├── src/                # Source code
│   ├── __init__.py
│   ├── data_loader.py
│   ├── model.py
│   └── evaluate.py
├── tests/              # Unit tests
├── requirements.txt
├── main.py
└── README.md
```

## Quick Start
```bash
git clone https://github.com/singiredds-boop/market-basket-analysis.git
cd market-basket-analysis
pip install -r requirements.txt
python main.py
```

## Results
> Run `python main.py` to see model metrics and outputs.

## Contributing
Pull requests are welcome! Please open an issue first to discuss what you'd like to change.

## License
MIT
