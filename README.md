# Project title

---
## Short summary

This project is an automated semantic segmentation paipeline for detecting marine oil-spills.It is a ResNet34 U-net trained on the roborder dataset. 
---
## Research question

How accuratly can a U-Net trained on the ROBORDER-dataset detect the 2018 cap corse oil-spill and how often does it confuse oil with look-alikes?


---
## Data sources

Training data: The used training data was the ROBORDER-dataset provided by Krestenitis et al. (2019) and can be inquired here https://m4d.iti.gr/oil-spill-detection-dataset/
Cap corse scene: A Sentinel-1 dual-polarization (VV+VH) GeoTIFF of the collision oil spill north of Corsica taken on 9 October 2018 at 17:14 CEST. (Copernicus browser)


---
## Methods

Briefly explain the main workflow and method choices.

---
## Repository structure

├── oil-spill_detection.ipynb     # Jupyter notebook containing the sematnig segmentation pipeline
├── README.md                    # Project documentation and instructions
├── data/                        # Input data not in repository due to file size
│   ├── train/
│   │   ├── images/              # ROBORDER training images
│   │   └── labels/              # Training RGB-masks
│   ├── test/
│   │   ├── images/              # ROBORDER test iamges
│   │   └── labels/              # Test RGB-mask
│   └── test2.tiff               # Sentinel-1 GeoTIFF of the 2018 Cap Corse oil spill
└── output/                      # Generated tiles models and predictions

---
## How to run

git clone <your-repository-url>
   cd <your-repository-folder>
   pip install geoai-py torch torchvision rasterio numpy scipy matplotlib pandas scikit-learn tqdm jupyter
   
download the training data and place them in the correct folder accordingly to the provided Repository structure

---
## Results

Summarise the key result and link to important figures or outputs.

---
## Limitations

State important limitations, uncertainties or incomplete parts.

---
## AI use

Claude(Anthropic) was used for writing and debugging the python code. The modelling decisions, instructions, output and intepretations were verified and and carried out by me.

---
## Licence and citation

Explain how the project code, figures or data may be reused, if applicable.