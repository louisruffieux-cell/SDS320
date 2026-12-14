# Automated Detection of marine oil-spills using semantic segmentation

---
## Short summary

This project is an automated semantic segmentation pipeline for detecting marine oil-spills.It is a ResNet34 U-net trained on the roborder dataset. 
---
## Research question

How accuratly can a U-Net trained on the ROBORDER-dataset detect the 2018 cap corse oil-spill and how often does it confuse oil with look-alikes?


---
## Data sources

Training data: The used training data was the ROBORDER-dataset provided by Krestenitis et al. (2019) and can be inquired here https://m4d.iti.gr/oil-spill-detection-dataset/
Cap corse scene: A Sentinel-1 dual-polarization (VV+VH) GeoTIFF of the collision oil spill north of Corsica taken on 9 October 2018 at 17:14 CEST. (Copernicus browser)


---
## Methods

As a method semantic segmentation was chosen

---

## Repository structure

```text
├── oil-spill_detection.ipynb     # Jupyter notebook containing the semantic segmentation pipeline
├── README.md                     # Project documentation and instructions
├── data/                         # Input data (not in repository due to file size)
│   ├── train/
│   │   ├── images/               # ROBORDER training images
│   │   └── labels/               # Training RGB masks
│   ├── test/
│   │   ├── images/               # ROBORDER test images
│   │   └── labels/               # Test RGB masks
│   └── corsica_scene.tiff                # Sentinel-1 GeoTIFF of the 2018 Cap Corse oil spill
└── output/                       # Generated tiles, models, and predictions
```
## How to run

```bash
   git clone [https://github.com/louisruffieux-cell/SDS320.git](https://github.com/louisruffieux-cell/SDS320.git)
   cd SDS320
   conda env create -f environment.yml
   conda activate sds320-oil-spill
   ```

   
download the training data and place them in the correct folder accordingly to the provided Repository structure

Also adjust data_root and data_output with your paths at the beginning of  notebook

---
## Results

Cap Corse scene: The geometry of the oil spill at cap corse was detected quite well. The length turned out to be 13% shorter than the ESA reported.
Oil vs. look-alike: 15.8% of truue oil pixels were classified as look-alikes. Look-alikes on the other hand were only predicted as oil 2% of the times
```text

	Class	Reference pixels	Precision	Recall	F1	IoU
ID						
1	Sea	80898343	0.984	0.956	0.970	0.942
2	Oil	955614	0.578	0.665	0.618	0.447
3	Look-Alike	4632632	0.622	0.765	0.686	0.522
4	Ship	11030	0.293	0.783	0.427	0.271
5	Land	2877381	0.693	0.949	0.801	0.669

```





---
## Limitations


One main limitation is the seperation of mineral oil spills to look-alikes like calm water. 
Model prediciton from SAR images rely on pre-processing for them to resemble the train images better. 

---
## AI use

The Python code was entirely written and debugged by Claude. I gave Claude the commands for writing a code, providing it with information on training dataset, and the code provided on the course homepage for semantic segmentation. For my understanding on the code, I wrote the annotations in the notebook myself. .

---
## Licence and citation

The code can be reused without any further citations. 