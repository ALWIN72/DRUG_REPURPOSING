🧠 Drug-Disease Association Predictor
A Graph Neural Network (GNN) system that predicts associations between drugs and diseases using biological knowledge graphs from the Comparative Toxicogenomics Database (CTD).

📋 Overview
This project constructs a biological knowledge graph from CTD data and uses Graph Convolutional Networks (GCN) to predict potential drug-disease relationships. The system can identify novel therapeutic applications for existing drugs and understand disease mechanisms through network analysis.

🎯 Features
Data Integration: Processes multiple CTD datasets (drug-gene, gene-disease, drug-disease)

Knowledge Graph Construction: Builds heterogeneous graphs with multiple node and edge types

Graph Neural Network: Implements GCN for semi-supervised node classification

Similarity Analysis: Computes cosine similarity between drug and disease embeddings

Multi-relational Modeling: Handles different biological relationship types

🏗️ Architecture
Data Flow
CTD TSV Files → Data Processor → Knowledge Graph → GCN Model → Predictions

Node Types: Drugs, Diseases, Genes

Edge Types: Drug-gene interactions, Gene-disease associations, Drug-disease relationships

Model Architecture
2-layer Graph Convolutional Network (GCN)

Hidden Dimensions: 16 units

Activation: ReLU with Dropout (0.5)

Loss Function: Cross Entropy

Optimizer: Adam (lr=0.01, weight_decay=5e-4)

📊 Dataset
Required Files
Place these CTD TSV files in the project directory:

ctd_drug_disease.tsv - Direct drug-disease relationships

ctd_drug_gene.tsv - Drug-gene interactions

ctd_gene_disease.tsv - Gene-disease associations

Target Diseases
Alzheimer Disease (MESH:D000544)

Osteoporosis (MESH:D015179)

🚀 Installation
Prerequisites
bash
Python 3.8+
pip install torch torch-geometric pandas networkx scikit-learn matplotlib
Dependencies
python
torch>=1.9.0
torch-geometric>=2.0.0
pandas>=1.3.0
networkx>=2.6.0
scikit-learn>=1.0.0
numpy>=1.21.0
💻 Usage
Basic Execution
bash
python drug_disease_predictor.py
Step-by-Step Process
Data Loading: Automatically loads and cleans CTD TSV files

Graph Construction: Builds knowledge graph with nodes and edges

Feature Generation: Creates node features based on type and network properties

Model Training: Trains GCN for 100 epochs

Evaluation: Computes accuracy and AUC metrics

Prediction: Generates drug-disease similarity scores

Example Output
text
=== NETWORK STATISTICS ===
Diseases: 2
Drugs: 1500
Genes: 8000
Total edges: 25000

Starting GCN Training...
Epoch: 010, Loss: 0.4523, Test Acc: 0.7500, Test AUC: 0.8123

--- Example Prediction ---
Drug: Donepezil (MESH:D000123)
Similarity to Alzheimer Disease: 0.8943
Similarity to Osteoporosis: 0.2341
📈 Results Interpretation
Metrics
Accuracy: Classification accuracy on disease nodes

AUC-ROC: Area under ROC curve (ranking quality)

Cosine Similarity: Measures association strength between drugs and diseases

Interpretation Guide
High similarity scores indicate strong predicted associations

Model learns from network structure and biological relationships

Predictions are based on graph connectivity and feature propagation

🔬 Scientific Applications
Drug Repurposing
Identify new therapeutic uses for existing drugs by finding high similarity to disease embeddings.

Mechanism Understanding
Analyze which genes and pathways connect drugs to diseases through the knowledge graph.

Biomarker Discovery
Identify key genes that serve as bridges between drug targets and disease mechanisms.

🛠️ Customization
Adding New Diseases
python
self.diseases = {
    'MESH:D000544': 'Alzheimer Disease',
    'MESH:D015179': 'Osteoporosis',
    'MESH:D001249': 'New Disease'  # Add new entries
}
Modifying Model Architecture
python
class EnhancedGCN(torch.nn.Module):
    def __init__(self, num_node_features, hidden_channels, num_classes):
        super().__init__()
        self.conv1 = GCNConv(num_node_features, hidden_channels)
        self.conv2 = GCNConv(hidden_channels, hidden_channels//2)  # Additional layer
        self.conv3 = GCNConv(hidden_channels//2, num_classes)
📁 Project Structure
text
drug_disease_predictor/
│
├── drug_disease_predictor.py    # Main implementation
├── ctd_drug_disease.tsv         # CTD data files
├── ctd_drug_gene.tsv
├── ctd_gene_disease.tsv
├── requirements.txt
└── README.md
⚠️ Limitations
Data Quality: Dependent on CTD data completeness and accuracy

Graph Size: Performance may vary with graph scale

Interpretability: GNN decisions can be complex to interpret biologically

Validation: Requires experimental validation for predictions

🔮 Future Enhancements
Add attention mechanisms (GAT)

Incorporate additional data sources (DrugBank, DisGeNET)

Implement explainable AI for prediction interpretation

Add web interface for easy interaction

Support for multi-modal data integration

📚 References
Comparative Toxicogenomics Database: ctdbase.org

Kipf, T. N., & Welling, M. (2016). Semi-Supervised Classification with Graph Convolutional Networks

Torch Geometric: pytorch-geometric.readthedocs.io

👥 Contributors
[Your Name]

[Add team members]

📄 License
This project is licensed under the MIT License - see the LICENSE file for details.

🤝 Contributing
Fork the repository

Create a feature branch (git checkout -b feature/AmazingFeature)

Commit your changes (git commit -m 'Add some AmazingFeature')

Push to the branch (git push origin feature/AmazingFeature)

Open a Pull Request

⭐ If you find this project useful, please give it a star!
