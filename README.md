# Image to 3D Model (`microsoft/TRELLIS.2-4B`) on Google Colab

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/ImpactG1/Image-to-3d/blob/main/TRELLIS2_Image_to_3D_Colab.ipynb)

This repository contains a ready-to-use Google Colab notebook ([TRELLIS2_Image_to_3D_Colab.ipynb](./TRELLIS2_Image_to_3D_Colab.ipynb)) that:

1. **Downloads `microsoft/TRELLIS.2-4B` directly into your Google Drive** (zero bytes downloaded to your PC).
2. **Creates two separate folders in Google Drive**:
   - `MyDrive/TRELLIS2_AI_Model` — stores `TRELLIS.2-4B` weights and Hugging Face/PyTorch caches so subsequent Colab sessions skip re-downloading.
   - `MyDrive/TRELLIS2_3D_Outputs` — stores all generated `.glb` 3D models, input image copies, and optional preview `.mp4` turntable videos.
3. **Converts any uploaded image into a PBR-textured `.glb` 3D model** using either:
   - **Option A:** Direct Colab upload widget inside the notebook
   - **Option B:** Interactive Gradio Web UI with a live 3D viewer

## Quick Start

1. Click the **Open in Colab** badge above (or open [Google Colab](https://colab.research.google.com/) and choose **GitHub → `ImpactG1/Image-to-3d`**).
2. Select a high-VRAM GPU runtime: **Runtime → Change runtime type → A100 GPU** (or **L4 GPU**, 24 GB+).
   - *Note:* `microsoft/TRELLIS.2-4B` officially recommends **>= 24 GB VRAM**. Free Colab T4 (15 GB VRAM) is likely to run out of memory even with `low_vram=True`.
3. Accept Meta's gated repository terms on Hugging Face for `facebook/dinov3-vitl16-pretrain-lvd1689m` (and `briaai/RMBG-2.0` if prompted) and create a Hugging Face **Read** token.
4. Run Cells **1 → 4** in order, then run either **5A** (direct upload) or **5B** (Gradio web UI).
