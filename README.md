# Multi-Class Graph-Based Tissue Context Modeling for Lymph Node Segmentation

<img src="assets/pipeline_schematic.jpg" width="500">

Official code release for the manuscript:  
**“Multi-Class Graph-Based Tissue Context Modeling for Lymph Node Segmentation in Complex Histology Resections”**  
*Journal of Pathology Informatics, 2026*

This repository provides end-to-end inference pipelines for:

- **GTFuse** (multi-class SegFormer + Graph Convolutional Network), originally presented and published in [*MIUA 2025*](https://link.springer.com/chapter/10.1007/978-3-031-98694-9_7)
- **nnUNet baselines** (binary and multi-class segmentation)
- **nnUNet + Graph Transformer hybrid** (context-aware refinement using superpixel graphs)

> **Note:** Model weights are uploaded to **Zenodo** (link: https://zenodo.org/records/24747116).


---

## 📁 Repository Contents

| Path / Name               | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| `nnunetgraph.ipynb`      | Google Colab Inference notebook for nnUNet (binary/multiclass) and nnUNet+Graph pipeline |
| `GTFuse.ipynb`           | Google Colab Inference notebook for original GTFuse model                                |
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

## 🔗 Pretrained Weights (available in [Zenodo](https://zenodo.org/records/24747116))

- ✅ nnUNet 4-class model + graph transformer 
- ✅ Binary nnUNet baseline 
- ✅ GTFuse SegFormer + GCN weights 


---

## 🧪 Sample Data

Sample WSIs at 0.625× magnification from the Camelyon17 dataset are provided in `sample_input_0625x/` to test inference.


---

## 📚 Citation

If you use this code, please cite: (manuscript accepted, not published yet. Citation will be included soon)


