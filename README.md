# Leaf Disease Detection using Image Processing

Detect and identify diseases in plant leaves using classical image processing and a multi class SVM classifier. The pipeline includes image acquisition, preprocessing for noise removal and contrast enhancement, segmentation using K means, Otsu thresholding, and RGB to HSI conversion, feature extraction with GLCM, and classification using multi class SVM. See the report in `docs/Project_Report.pdf` for details.

**Workflow**: Image acquisition → preprocessing → segmentation → feature extraction → classification.

## Key methods
- Contrast stretching and histogram equalization for enhancement
- Segmentation with K means and Otsu thresholding
- Color space conversion RGB to HSI
- Texture features from GLCM: ASM, ENT, CON, COR at 0, 45, 90, 135 degrees
- Multi class SVM for classification

## Repo layout
```
leaf-disease-detection/
├─ matlab/                  # MATLAB code and scripts
│  ├─ Detect.m              # Main driver script (paste your final version here)
│  ├─ Training_Data.mat     # Place training features here (not included)
│  ├─ Accuracy_Data.mat     # Place accuracy data here (not included)
├─ data/                    # Your images or dataset subsets
├─ docs/
│  └─ Project_Report.pdf    # Uploaded report
├─ .gitignore
├─ LICENSE
├─ CITATION.cff
├─ CONTRIBUTING.md
└─ README.md
```

## Repository Structure
- `src/` → Core MATLAB scripts and helper functions
- `gui/` → Graphical User Interface (MATLAB .m and .fig files)
- `data/` → Training and accuracy datasets (.mat files)
- `docs/` → Project report and documentation

## Getting started
1. Install MATLAB or Octave and Image Processing Toolbox. MATLAB is recommended.
2. Put your dataset under `data/`. Keep large raw datasets out of git or use Git LFS.
3. Put `Training_Data.mat` and `Accuracy_Data.mat` under `matlab/` if you have them.
4. Open `matlab/Detect.m` in MATLAB and run it.

## MATLAB entry point
`matlab/Detect.m` contains a reference driver script that loads an image, enhances contrast, segments with K means and Otsu, extracts GLCM features, and calls SVM. Use it as a template and replace with your final code.

## Dataset
The project works with leaf images labeled as Alternaria Alternata, Anthracnose, Bacterial Blight, Cercospora Leaf Spot, and Healthy. Segment the image to remove background, then extract features and classify.

## References
See `docs/Project_Report.pdf` for literature and algorithm details.

## How to cite
If you use this code or report in academic work, please cite the report and include the IEEE references listed inside the PDF.

## License
This project is released under MIT for code. Dataset licensing depends on the source and must be checked separately.
