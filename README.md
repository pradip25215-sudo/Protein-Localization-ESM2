# Protein-Localization-ESM2
Deep Learning-based Protein Subcellular Localization using ESM-2 Embeddings and PyTorch
Protein Subcellular Localization using ESM-2 + PyTorch
Predicting where a protein localizes inside the cell (Nuclear / Cytoplasmic / Membrane) using embeddings from Facebook's ESM-2 protein language model and a simple neural network classifier built in PyTorch.
This was a weekend project I did to learn protein language models and transfer learning for biological sequence data.
What this project does

Takes 45 well-known human protein sequences from UniProt (15 each for nuclear, cytoplasmic, membrane)
Passes them through ESM-2 (esm2_t6_8M_UR50D) to get 320-dimensional embeddings
Trains a 3-layer feedforward neural network on these embeddings
Evaluates with confusion matrix, ROC curves, t-SNE visualization

Model architecture
Protein Sequence → ESM-2 → 320-dim embedding
→ FC(320→256) + BN + ReLU + Dropout
→ FC(256→128) + BN + ReLU + Dropout  
→ FC(128→64) + BN + ReLU + Dropout
→ FC(64→3) → prediction
Results
The dataset is small (45 proteins, only 7 in test set), so accuracy numbers should be taken with that context.
MetricValueTest Accuracy57.1% (4/7 correct)Cytoplasmic AUC0.92Nuclear AUC0.80Membrane AUC0.60Val Accuracy (best)~85-100%Epochs200
The small test set makes metrics noisy — but the model clearly learns meaningful patterns. Cytoplasmic proteins got AUC of 0.92 which is quite good. The t-SNE plot also shows membrane proteins clustering separately, which makes biological sense since they have signal peptides and transmembrane domains that ESM-2 picks up.
Training curves
Show Image
Confusion matrix
Show Image
ROC curves
Show Image
t-SNE of ESM-2 embeddings
Show Image
How to run
Open in Google Colab (set runtime to GPU):
bashpip install fair-esm torch scikit-learn matplotlib seaborn pandas
Then run all cells in Protein_Localization_ESM2.ipynb. Takes about 10-15 min.
What I learned

How protein language models (ESM-2) encode biological information into fixed-length vectors
Transfer learning workflow: freeze pretrained model → extract features → train classifier on top
Even with a tiny dataset, the embeddings capture real biological signals (membrane vs soluble proteins)
With a bigger dataset (500+ proteins from SwissProt), accuracy would improve a lot

Things I'd improve next

Use full-length sequences instead of fragments (need more GPU memory)
Try the larger ESM-2 model (650M params)
Add more classes — ER, mitochondria, golgi
Use attention pooling instead of mean pooling over residues
Benchmark against simple baselines like amino acid composition + Random Forest

Files

Protein_Localization_ESM2.ipynb — main notebook (run this)
training_curves.png / confusion_matrix.png / roc_curves.png / tsne_embeddings.png — result plots
best_model.pt — saved model weights

Tools used
Python, PyTorch, ESM-2 (fair-esm), scikit-learn, matplotlib, seaborn
References

Rives et al. (2021). Biological structure and function emerge from scaling unsupervised learning to 250 million protein sequences. PNAS.
Lin et al. (2023). Evolutionary-scale prediction of atomic-level protein structure with a language model. Science.


Pradip Palekar | MT25215 | M.Tech Computational Biology, IIIT Delhi
pradip25215@iiitd.ac.inContentpdfpdfpdfMosquito_PLT_Pipeline_Report_new.docxdocxDSG_Final_PPT (3).pptxpptxGroup8_ACB.zipzipPradip_MT25215_assignment1 (1).RRpdfpdfpdfGroup8_ACB.zipzippdf1778853463195_best_model.ptpt1778853463199_Protein_Localization_ESM2.ipynbipynb1778853463200_README.md137 linesmd
