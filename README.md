# Multi-Lingual Cyberbullying Detection Framework

\<p align="center">   \<b>A Privacy-Preserving Cyberbullying Detection Framework Using Federated Learning and Blockchain\</b> \</p>

\<p align="center">   \<img src="[https://img.shields.io/badge/Python-3.x-blue?logo=python](https://img.shields.io/badge/Python-3.x-blue?logo=python)" />   \<img src="[https://img.shields.io/badge/Deep%20Learning-PyTorch-red?logo=pytorch](https://img.shields.io/badge/Deep%20Learning-PyTorch-red?logo=pytorch)" />   \<img src="[https://img.shields.io/badge/NLP-Multilingual-green](https://img.shields.io/badge/NLP-Multilingual-green)" />   \<img src="[https://img.shields.io/badge/Federated%20Learning-Privacy%20Preserving-orange](https://img.shields.io/badge/Federated%20Learning-Privacy%20Preserving-orange)" />   \<img src="[https://img.shields.io/badge/Blockchain-Integrated-purple](https://img.shields.io/badge/Blockchain-Integrated-purple)" /> \</p>

## 📌 Overview

The **Multi-Lingual Cyberbullying Detection Framework** is a machine learning-based research project designed to detect cyberbullying in multilingual social media content while preserving user privacy.

The framework integrates **Federated Learning (FL)** and **Blockchain technology** to support collaborative model training without requiring raw social media text to be shared between participating clients.

It focuses on detecting cyberbullying in Bangla, English, and Banglish social media comments collected from platforms such as Facebook, Instagram, Twitter, and YouTube.

## 🎯 Key Features

- **Multilingual Detection:** Supports Bangla, English, and Banglish text.
- **Privacy-Preserving Learning:** Uses Federated Learning to train models across multiple clients.
- **Blockchain Integration:** Maintains verifiable records of federated model update metadata.
- **Deep Learning Models:** Implements BiLSTM and LSTM-based architectures.
- **Machine Learning Models:** Includes Random Forest and XGBoost for comparative evaluation.
- **IID and Non-IID Evaluation:** Evaluates model performance under different data distribution settings.
- **Data Privacy:** Raw text data remains at participating clients during federated training.

## 🏗️ System Architecture

The proposed framework consists of the following major components:

1. **Data Collection:** Collects multilingual social media comments.
2. **Text Preprocessing:** Performs text cleaning, normalization, and duplicate removal.
3. **Client Distribution:** Distributes data among federated clients under IID and Non-IID settings.
4. **Local Model Training:** Trains deep learning models locally at each client.
5. **Federated Aggregation:** Uses Federated Averaging (FedAvg) to aggregate local model updates.
6. **Blockchain Integration:** Records and verifies federated update metadata.
7. **Global Model Evaluation:** Evaluates the aggregated model using classification performance metrics.

## 🧠 Technologies Used

| Category             | Technologies           |
| -------------------- | ---------------------- |
| Programming Language | Python                 |
| Deep Learning        | PyTorch                |
| NLP                  | Transformers           |
| Machine Learning     | Scikit-learn, XGBoost  |
| Federated Learning   | FedAvg                 |
| Blockchain           | Blockchain Integration |
| Data Processing      | Pandas, NumPy          |
| Model Architecture   | BiLSTM, LSTM           |

## 🧪 Experimental Setup

The experimental framework evaluates federated learning under different data distribution scenarios.

- Number of Clients: 5
- Federated Learning Rounds: 10
- Data Distribution: IID and Non-IID
- Non-IID Distribution: Dirichlet distribution (α = 0.5)
- Local Training Epochs: 1
- Batch Size: 64
- Optimizer: Adam
- Learning Rate: 0.001
- Aggregation Algorithm: FedAvg

## 📊 Model Evaluation

The framework considers standard classification metrics:

- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix

The experimental analysis compares centralized machine learning approaches and federated recurrent neural network models under different data distribution settings.

## 🔐 Privacy and Security

The framework combines Federated Learning and Blockchain to improve the privacy and integrity of collaborative model training.

- Raw social media text remains at participating clients.
- Model updates are aggregated through the federated learning process.
- Blockchain records provide verifiable update metadata.
- Update verification supports the integrity of the federated training workflow.

**Note:** Federated Learning and blockchain integration support privacy and integrity, but do not independently guarantee complete privacy or security.

## 🚀 Research Contributions

1. A multilingual cyberbullying detection framework for Bangla, English, and Banglish.
2. Integration of Federated Learning for privacy-preserving collaborative training.
3. Blockchain-based verification and recording of federated update metadata.
4. Comparative evaluation of recurrent neural network and traditional machine learning models.
5. Experimental investigation of IID and Non-IID data distribution scenarios.

## 📁 Repository Structure

```text
Multi-Lingual-Cyberbullying-Detection/
│
├── dataset/
├── preprocessing/
├── models/
│   ├── bilstm/
│   ├── lstm/
│   ├── random_forest/
│   └── xgboost/
│
├── federated_learning/
├── blockchain/
├── evaluation/
├── results/
├── requirements.txt
├── main.py
└── README.md
```

*Note: The directory structure above is a suggested organization. Adjust it to match the actual repository files.*

## ⚙️ Installation

Clone the repository:

```bash
git clone https://github.com/Foysalahmad124/Multi-Lingual-Cyberbullying-Detection.git
```

Navigate to the project directory:

```bash
cd Multi-Lingual-Cyberbullying-Detection
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the project (if `main.py` is the actual entry point):

```bash
python main.py
```

## 👨‍💻 Author

**Foysal Ahmad**  
Software Engineer | Researcher

- 🌐 **Portfolio:** [foysalahmad.netlify.app](https://foysalahmad.netlify.app)
- 💻 **GitHub:** [Foysalahmad124](https://github.com/Foysalahmad124)

## 📬 Contact

For research collaboration, project discussions, or professional inquiries, feel free to connect through my portfolio or GitHub profile.

## 📄 License

This project is intended for academic and research purposes. Please contact the author for information about reuse and licensing.
