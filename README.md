# Multi-Model NER Benchmark for Materials Science

This repository implements a comprehensive benchmark comparing three transformer models on 8 materials science NER datasets, adapted for VS Code environment.

## 🚀 Features

- **3 Models**: SciBERT, MatSciBERT, MATBERT
- **8 Datasets**: Various materials science NER tasks  
- **Local Storage**: Results saved to `./materials_ner_reports/` and models to `./benchmark_runs/`
- **Real-world Evaluation**: Tests on actual scientific papers
- **Performance Tracking**: F1, precision, recall metrics

## 📁 Project Structure

```
./
├── FINAL_NER.ipynb          # Main benchmark notebook
├── dataset/                 # NER datasets (JSON format)
│   ├── glass_non_glass.json
│   ├── matscholar.json
│   ├── sc_comics.json
│   ├── sofc_sent.json
│   ├── sofc_token.json
│   ├── structured_re.json
│   ├── synthesis_actions.json
│   └── synthesis_procedures.json
├── materials_ner_reports/   # Generated plots and results
└── benchmark_runs/          # Saved model checkpoints
```

## 🛠️ Setup Requirements

### Prerequisites
- Python 3.8+
- VS Code with Jupyter extension
- CUDA-capable GPU (recommended)

### Dependencies
```bash
pip install transformers>=4.41.0 datasets>=2.20.0 peft>=0.11.0 accelerate>=0.31.0 seqeval>=1.2.2 evaluate>=0.4.2 matplotlib>=3.7.0 plotly>=5.22.0 kaleido>=0.2.1 PyMuPDF>=1.23.6 scikit-learn>=1.3.0
```

## 📊 Usage

1. **Setup Environment**: Ensure the `dataset` folder is in your current working directory with all required JSON files
2. **Open Notebook**: Open `FINAL_NER.ipynb` in VS Code
3. **Run Cells**: Execute all cells sequentially
4. **View Results**: Check `materials_ner_reports/` for plots and evaluation results

## 📋 Dataset Format

Each JSON file contains records with token-level BIO annotations:

```json
{
  "tokens": ["The", "lithium", "oxide", "shows", "high", "conductivity"],
  "ner_tags": [0, 1, 2, 0, 0, 0]
}
```

**BIO Encoding:**
- `0` = O (Outside entity)
- `1` = B (Beginning of entity) 
- `2` = I (Inside entity)

## 🔬 Models Evaluated

- **SciBERT**: `allenai/scibert_scivocab_uncased`
- **MatSciBERT**: `m3rg-iitd/matscibert`
- **MATBERT**: `allenai/scibert_scivocab_uncased` (fallback)

## 📈 Evaluation Metrics

- Precision, Recall, F1-score
- Training time tracking
- Cross-dataset performance comparison
- Real-world paper evaluation

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 🙏 Acknowledgments

- Hugging Face Transformers library
- AllenAI for SciBERT
- Materials science NER dataset contributors