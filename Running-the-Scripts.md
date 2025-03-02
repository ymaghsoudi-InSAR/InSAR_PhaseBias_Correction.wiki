# Running the Scripts for Phase Bias Correction

This guide provides step-by-step instructions on how to run the scripts in this repository using the **test dataset**. Each script's purpose, expected inputs, and sample outputs are provided for reference.

## 📌 Overview of the Scripts

Below is a brief introduction to each script in the phase bias correction workflow. Click on each link for a detailed explanation, input/output requirements, and example results.

### **1️⃣ [PhaseBias_01_Read_Data.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_01_Read_Data)**
✔ **Purpose:** Reads and organizes wrapped interferograms and coherence data.  
✔ **Inputs:** Raw interferograms stored in the specified `root_path`.  
✔ **Outputs:** A structured dataset in Pickle format (`.pkl`) for further processing.

---

### **2️⃣ [PhaseBias_02_Loop_Closures.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_02_Loop_Closures)**
✔ **Purpose:** Computes loop closures (Δφ) from interferograms.  
✔ **Inputs:** Pickle files containing interferograms from step 1.  
✔ **Outputs:** A dictionary of calculated loop closures, stored in `All_loops_start_end.pkl`.

---

### **3️⃣ [PhaseBias_03_calibration_pars.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_03_calibration_pars)**
✔ **Purpose:** Estimates the calibration parameters `a_n`.  
✔ **Inputs:** Loop closures from step 2 and predefined configuration parameters.  
✔ **Outputs:** Mean `a_n` values, time-series plots, and histograms.

---

### **4️⃣ [PhaseBias_04_Inversion.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_04_Inversion)**
✔ **Purpose:** Estimates phase bias terms for base interferograms.  
✔ **Inputs:** Loop closures and coherence data.  
✔ **Outputs:** Estimated bias terms saved in `X_base_ifgs_biases.npy`.

---

### **5️⃣ [PhaseBias_05_Correction.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_05_Correction)**
✔ **Purpose:** Applies phase bias correction to the interferograms.  
✔ **Inputs:** Original interferograms and estimated bias terms.  
✔ **Outputs:** Corrected interferograms in GeoTIFF format.

---

Click on any script name for **detailed information**, **example outputs**, and **instructions on how to run it**.

