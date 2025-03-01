
# Data Preparation for Phase Bias Correction

This guide provides instructions on how to prepare the input data before running the scripts in this repository. It explains the required input data structure, configuration settings, and dataset organization.


---
## 📌 Prerequisites

Before preparing the data, ensure that you have:  

✔ Installed all required dependencies (**see the [Installation Guide](https://github.com/ymaghsoudi-InSAR/wiki/Installation)**).  

✔ Downloaded the **test dataset** (**see the [main repository page](https://github.com/ymaghsoudi-InSAR)**).  

✔ Organized the **input interferograms** and **coherence data** correctly (**see below**).  

✔ Properly configured the **`config.txt`** file (**see below**).  


## 📌 Prerequisites
Before preparing the data, ensure that you have:
✔ Installed all required dependencies (**see the [Installation Guide](https://github.com/ymaghsoudi-InSAR/wiki/Installation)**).
✔ Downloaded the test dataset (**see the [main repository page](https://github.com/ymaghsoudi-InSAR)**).
✔ Organized the input interferograms and coherence data correctly (see below).
✔ Properly configured the **`config.txt`** file (**see below**).


Before running the scripts, ensure you have:  
✔ Installed all required dependencies (**see the [Installation Guide](https://github.com/ymaghsoudi-InSAR/wiki/Installation)**).  
✔ Downloaded the **test dataset** (**see the [main repository page](https://github.com/ymaghsoudi-InSAR)**).  
✔ Properly configured the **`config.txt`** file (**see below**).  

---

## 📂 Input Data Structure
The input dataset consists of **wrapped interferograms** and their corresponding **coherence data**, organized as follows:

```bash
📂 interferograms/
    ├── 📂 20180512_20180518/
    │      ├── 20180512_20180518.geo.diff_pha.tif  # Wrapped phase
    │      ├── 20180512_20180518.geo.cc.tif        # Coherence data
    ├── 📂 20180518_20180524/
    │      ├── 20180518_20180524.geo.diff_pha.tif
    │      ├── 20180518_20180524.geo.cc.tif
    ├── ... (other interferometric pairs)
📂 metadata/
    ├── landmask.geo.tif   # Optional land mask

```
Each interferometric pair is stored in a subdirectory named using the format **`yyyymmdd_yyyymmdd`**, where `yyyymmdd` represents the dates of the acquisitions used to form the interferogram.

✅ **Wrapped Phase Files** (`.geo.diff_pha.tif`)  
These files store the **wrapped interferometric phase values**.  

✅ **Coherence Files** (`.geo.cc.tif`)  
These files contain the **coherence values** between the two acquisitions, indicating **signal quality**.  

✅ **Land Mask (Optional)** (`landmask.geo.tif`)  
A **geocoded land mask** can be included in the **`metadata/`** folder to **mask out non-land areas** (e.g., ocean).  

---

## ⚙ Configuring `config.txt`
The `config.txt` file controls the **processing settings**. Below is an example:

```ini
[DEFAULT]
# Path to input data
root_path = /gws/nopw/j04/nceo_geohazards_vol1/public/LiCSAR_products/82/082D_05125_020000/
output_path = /work/scratch-pw2/earyma

# If using LiCSAR data, provide frame ID
LiCSAR_data = yes
frame = 082D_05125_020000

# Time-series settings
start = 20170801
end = 20210101
interval = 6  # 6-day or 12-day intervals

# Multilooking factor (downsampling)
nlook = 1

# Calibration parameters
num_a = 2
estimate_an_values = no

# Default an values (used if estimate_an_values=no)
a1_6_day = 0.50
a2_6_day = 0.36
a3_6_day = 0.299
a4_6_day = 0.2476
a1_12_day = 0.494
a2_12_day = 0.297
a3_12_day = 0.24
a4_12_day = 0.22
```

### 🔹 Key Parameters

| Parameter              | Description |
|------------------------|-------------|
| **root_path / output_path** | Define where the input data is stored and where the output should be saved. |
| **LiCSAR_data / frame** | If set to `yes`, data will be automatically fetched from the LiCSAR portal (available for COMET-LiCSAR users on JASMIN). |
| **start / end** | Defines the time range of interferograms to process. |
| **interval** | Defines whether the dataset consists of 6-day or 12-day interferograms. |
| **nlook** | Multilooking factor (e.g., `10` reduces data resolution by a factor of `10`). |
| **estimate_an_values** | If `yes`, the script will estimate `a_n` values from the dataset (requires long-term interferograms). Otherwise, predefined values will be used. |


