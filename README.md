# SMARTBEAM-AI
🏗️ SmartBeam-AI: AI-Accelerated Topology Optimization & CAD Pipeline

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-2D_U--Net-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-Contour_&_Cutout-5C3EE8?style=for-the-badge&logo=opencv&logoColor=white)
![Autodesk Fusion](https://img.shields.io/badge/Autodesk_Fusion-CAD_&_STL-FF6F00?style=for-the-badge&logo=autodesk&logoColor=white)

> **From Finite Element Physics to Manufacturing-Ready 3D CAD in Milliseconds.**  
> An end-to-end generative structural design pipeline that replaces slow iterative **SIMP topology optimization** with a **Physics-Informed 2D U-Net surrogate (~13.2 ms inference)** and automatically exports **watertight 3D `.STL` meshes** refined in **Autodesk Fusion**.

---

## ⚡ At a Glance

| Feature | Specification |
| :--- | :--- |
| **Domain & Physical Scale** | 2D Cantilevered Beam (`64 × 32` & `128 × 64` Q4 FEA grids → `128 mm × 64 mm × 6 mm`) |
| **Physics Input Channels** | 4-Channel Tensor: `[ux_init, uy_init, strain_energy, target_volfrac]` |
| **Surrogate Architecture** | 2D Encoder–Decoder U-Net (`PyTorch`) with Volume-Fraction Consistency Loss |
| **Inference Speed** | **~13.2 ms / design** (real-time interactive design exploration vs. iterative FEA) |
| **CAD & Mesh Pipeline** | `OpenCV` upsampling/contour extraction + `mapbox-earcut` binary `.STL` export |
| **CAD Verification** | Imported, assembled, filleted, and inspected in **Autodesk Fusion** |

---

## 🔄 How It Works

```text
  [ Load & Boundary Conditions ]
                │
                ▼
  ┌───────────────────────────┐
  │ 1. SIMP 2D FEA Solver     │ ──► Generates Ground-Truth Topologies (64×32 & 128×64)
  └───────────────────────────┘
                │
                ▼
  ┌───────────────────────────┐
  │ 2. Physics Field Encoding │ ──► Extracts Initial Displacements (ux, uy) & Strain Energy
  └───────────────────────────┘
                │
                ▼
  ┌───────────────────────────┐
  │ 3. 2D U-Net Surrogate     │ ──► Predicts Optimal Material Density in ~13.2 ms
  └───────────────────────────┘
                │
                ▼
  ┌───────────────────────────┐
  │ 4. OpenCV → Binary .STL   │ ──► Smooths Contours, Extracts Truss Voids & Triangulates
  └───────────────────────────┘
                │
                ▼
  ┌───────────────────────────┐
  │ 5. Autodesk Fusion CAD    │ ──► Solid Modeling, Mounting Plate Assembly & Fillets
  └───────────────────────────┘
🧩 3D .STL CAD Showcase (cad/)
Click any .STL file inside the cad/ folder to interactively rotate and inspect the 3D mesh directly on GitHub:

CAD File	Resolution / Method	Engineering Highlights
unet_cantilever_beam_6mm.stl	64 × 32 U-Net Raw	Baseline discrete voxel-extruded mesh (6,452 triangles) showing element-level density boundaries.
unet_cantilever_smooth.stl	4× Upsampled + Fusion	Smooth organic cantilever profile integrated with a filleted mounting bracket in Autodesk Fusion.
truss_beam_128x64.stl	128 × 64 High-Res SIMP	Lightweight truss beam with internal load-bearing struts and multi-loop cutout pockets.
🖼️ Visual Results
1. Smoothed U-Net Cantilever Assembly (Autodesk Fusion)
2. High-Resolution 128 × 64 Truss Beam (Autodesk Fusion)
📂 Repository Layout
Directory tree

Tree

Code

smart-beam-ai/

Copy path

README.md

Copy path

.gitignore

Copy path

notebooks/

Copy path

smart_beam_ai.ipynb
Complete Colab pipeline: SIMP FEA, U-Net, OpenCV & STL

Copy path

cad/

Copy path

unet_cantilever_beam_6mm.stl
Voxel-extruded U-Net baseline mesh

Copy path

unet_cantilever_smooth.stl
Smoothed cantilever + support bracket assembly

Copy path

truss_beam_128x64.stl
High-res SIMP lightweight truss mesh

Copy path

assets/

Copy path

fusion_cantilever_assembly.png
Fusion CAD render of smooth cantilever bracket

Copy path

fusion_truss_beam.png
Fusion CAD render of 128×64 truss beam

Copy path
🚀 Quick Start
Open the Notebook: Launch notebooks/smart_beam_ai.ipynb in Google Colab (T4 GPU recommended).

Generate Dataset & Train: Run the SIMP solver cells to generate physics-encoded training pairs and train the 2D U-Net surrogate.

Export .STL Geometry: Run the OpenCV + Earcut post-processing cells to export watertight 128 × 64 × 6 mm .STL files.

Inspect in CAD: Open any .STL file from cad/ in Autodesk Fusion (Units: mm) for solid conversion, fillets, or structural simulation.

📚 Academic References
Bendsøe, M. P., & Sigmund, O. (2003). Topology Optimization: Theory, Methods, and Applications. Springer.

Sigmund, O. (2001). A 99 line topology optimization code written in Matlab. Structural and Multidisciplinary Optimization, 21(2), 120–127.

Ronneberger, O., Fischer, P., & Brox, T. (2015). U-Net: Convolutional Networks for Biomedical Image Segmentation. MICCAI 2015, 234–241.

Sosnovik, I., & Oseledets, I. (2019). Neural networks for topology optimization. Russian Journal of Numerical Analysis and Mathematical Modelling, 34(4), 215–223.

Nie, Z., Lin, T., Jiang, H., & Kara, L. B. (2021). TopologyGAN: Topology Optimization Using Generative Adversarial Networks Based on Physical Fields Over the Initial Domain. Journal of Mechanical Design, 143(3), 031715.


---

Ab ye dekho—**badges, summary table, clean ASCII flow diagram, interactive `.STL` guide, aur Fusion screenshots** ke saath ekdam modern open-source engineering repo jaisa lag raha hai! Isko `README.md` mein daal kar push karo aur batana kaisa laga!
