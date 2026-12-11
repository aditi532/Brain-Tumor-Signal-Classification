# Brain Tumor MRI Dataset: Download & Load Toolkit

A small toolkit for getting the Figshare brain tumor MRI dataset onto your machine and into Python, ready for modeling.

## Overview

The dataset contains **3,064 T1-weighted contrast-enhanced MRI slices** covering **three types of brain tumor** (meningioma, glioma and pituitary tumor). Each slice comes with its tumor class label and a tumor mask.

That makes it suitable for several computer vision tasks:

- Image classification
- Object detection
- Semantic and instance segmentation

The data was originally published on [Figshare](https://figshare.com/articles/brain_tumor_dataset/1512427) in MATLAB v7.3 format. This repo provides shell commands to fetch and unpack it, plus a script to convert it into NumPy arrays.

![Dataset overview](https://github.com/guillaumefrd/brain-tumor-mri-dataset/blob/master/images/slices_example.png?raw=true)

## Quick Start

### 1. Download and unpack

```bash
# Create a working directory
mkdir brain_tumor_dataset && cd brain_tumor_dataset

# Fetch the archive from Figshare
wget https://ndownloader.figshare.com/articles/1512427/versions/5

# Extract it and remove the zip
unzip 5 && rm 5
```

The data ships as a split archive, so merge the parts into one zip and repair it:

```bash
cat brainTumorDataPublic_* > brainTumorDataPublic_temp.zip
zip -FF brainTumorDataPublic_temp.zip --out data.zip

# Clean up the split parts
rm brainTumorDataPublic_*
```

Finally, extract the full archive:

```bash
unzip data.zip -d data && rm data.zip
```

### 2. Verify

```bash
ls data | wc -l   # should print 3064
```

### 3. Convert to NumPy

Install the dependencies:

```bash
pip install numpy opencv-python hdf5storage
```

Then run the conversion script, passing the dataset directory:

```bash
python matlab_to_numpy.py ~/brain_tumor_dataset
```

| Option | Short | Default | Description |
|---|---|---|---|
| `--image-dimension` | `-d` | `512` | Output image size (pixels) |

## Explore the Data

The [visualization notebook](https://github.com/guillaumefrd/brain-tumor-mri-dataset/blob/master/data_visualization.ipynb) walks through:

- Class distribution across the dataset
- 2D slices overlaid with their tumor masks
- Close-ups of the tumor regions

## Citation

If you use this dataset, please cite the original author:

```bibtex
@article{Cheng2017,
  author = "Jun Cheng",
  title  = "{brain tumor dataset}",
  year   = "2017",
  month  = "4",
  url    = "https://figshare.com/articles/brain_tumor_dataset/1512427",
  doi    = "10.6084/m9.figshare.1512427.v5"
}
```
```
