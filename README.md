# Multi-Class Graph-Based Tissue Context Modeling for Lymph Node Segmentation

<img src="assets/pipeline_schematic.jpg" width="500">

Official code release for the manuscript:  
**“Multi-Class Graph-Based Tissue Context Modeling for Lymph Node Segmentation in Complex Histology Resections”**  
*Artificial Intelligence in Medicine (under review, 2025)*

This repository provides end-to-end inference pipelines for:

- **GTFuse** (multi-class SegFormer + Graph Convolutional Network), originally published in *MIUA 2025*
- **nnUNet baselines** (binary and multi-class segmentation)
- **nnUNet + Graph Transformer hybrid** (context-aware refinement using superpixel graphs)

> **Note:** Model weights will be uploaded to **Zenodo upon acceptance** of the manuscript.


---

## 📁 Repository Contents

| Path / Name               | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `nnunetgraph.ipynb`      | Inference notebook for nnUNet (binary/multiclass) and nnUNet+Graph pipeline |
| `GTFuse.ipynb`           | Inference notebook for original GTFuse model                                |
| `sample_input_0625x/`    | Sample WSIs resized to 0.625× (Camelyon17 subset)                           |
| `GTFuse_weights/`        | *(from Zenodo)* SegFormer + GCN weights for GTFuse                          |
| `GraphTransformerModel/` | *(from Zenodo)* Graph Transformer weights                                   |
| `Dataset_007_LNmulti/`   | *(from Zenodo)* Multi-class nnUNet 5-fold ensemble weights                  |
| `Dataset_008_LNbin/`     | *(from Zenodo)* Binary nnUNet 5-fold ensemble weights                       |
| `assets/`                | Architecture diagram.                                                       |
| `requirements.txt`       | Python dependencies                                                         |
| `README.md`              | Project documentation                                                       |


---

## ⚡ Quick Inference

Run the models using the following notebooks:

- ✅ **nnUNet models (binary, multi-class, multi-class + graph):** `nnunetgraph.ipynb`
- ✅ **GTFuse model:** `GTFuse.ipynb`


---

## 🔗 Pretrained Weights (coming soon)

- ✅ nnUNet 4-class model + graph transformer — *(Zenodo link upon acceptance)*
- ✅ Binary nnUNet baseline — *(Zenodo link upon acceptance)*
- ✅ GTFuse SegFormer + GCN weights — *(Zenodo link upon acceptance)*


---

## 🧪 Sample Data

Sample WSIs at 0.625× magnification from the Camelyon17 dataset are provided in `sample_input_0625x/` to test inference.


---

## 📚 Citation

If you use this code, please cite: <>


