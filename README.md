AI-Driven Drug Repurposing Tool

This project demonstrates an approach to identifying new potential uses for existing drugs (drug repurposing) by leveraging complex relationships found in public biological and chemical databases.

💊 Project Goal

To find novel candidates for treating diseases (like Alzheimer's and Osteoporosis) by connecting existing drugs to diseases through intermediate genes. This is achieved using a specialized Artificial Intelligence technique called a Graph Convolutional Network (GCN).

🧬 How the System Works (The Science)

The system is built on data from the Comparative Toxicogenomics Database (CTD), which contains millions of known connections between Chemicals/Drugs, Genes, and Diseases.
Network Creation: We model the entire CTD dataset as a massive Heterogeneous Graph. In this graph, drugs, genes, and diseases are nodes, and the known relationships (e.g., "Drug affects Gene," "Gene is associated with Disease") are the edges.

Learning Embeddings: The Graph Convolutional Network (GCN) is trained to analyze the structure of this network. It learns a numerical representation (an embedding) for every drug, gene, and disease. Nodes that are functionally similar or close in the network will have similar embeddings.

Prediction (Repurposing): To predict if a drug can treat a disease, we measure the Cosine Similarity between the drug's embedding and the disease's embedding.
High Similarity $\implies$ The drug's neighborhood in the network is very similar to the disease's neighborhood. The GCN predicts a high probability of a connection, suggesting a repurposing candidate.

Low Similarity $\implies$ No strong predicted connection.

📊 Interpreting the Web Application Results
The index.html file provides an interactive table of predicted candidates.
| Element | Meaning | How to Interpret |
| Chemical/Drug | The drug being considered for repurposing. | Click the name to see the predicted interaction path. |
| Inference Score | A calculated measure of similarity between the drug and disease embeddings. | Scores $> 10$ are strong candidates. This is the core prediction. |
| Direct Evidence | Indicates if CTD already contains a known treatment/association (i.e., this isn't a new prediction). | "No Direct Evidence" means the GCN found a novel, repurposing candidate. |
| Inference Gene | The gene(s) that link the drug's effect to the disease's mechanism, often forming the path: Drug $\rightarrow$ Gene $\rightarrow$ Disease. | This is the biological hypothesis justifying the repurposing prediction. |
These additions should dramatically improve the user experience by providing clear, visual, and textual guidance on both the results and the underlying methodology! Let me know if you would like to refine the explanation of the Inference Score or expand the filtering options in the table.
