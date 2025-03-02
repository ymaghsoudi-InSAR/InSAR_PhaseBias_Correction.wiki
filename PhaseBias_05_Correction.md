# 🌀 PhaseBias_05_Correction.py  

This script applies **phase bias correction** to interferograms using the estimated bias terms for the **base interferograms**. The corrected interferograms are then saved in **GeoTIFF format** for further analysis.

---

## ⚙ Workflow  

### **1️⃣ Inputs**  
✔ **Original Wrapped Interferograms & Coherence Data** (from [`PhaseBias_01_Read_Data.py`](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_01_Read_Data)).  
✔ **Estimated Bias Terms for Base Interferograms** (from [`PhaseBias_04_Inversion.py`](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_04_Inversion)).  
✔ **Calibration Parameters (*a_n*)** (from [`PhaseBias_03_calibration_pars.py`](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_03_calibration_pars)).  
✔ **Max Connections (`max_con`)** – Defines the maximum number of connections to be corrected:  
   - `max_con=5` corrects interferograms up to **30-day intervals** for a **6-day acquisition interval**.  
   - Can be adjusted as needed.

---

### **2️⃣ Bias Term Estimation for Desired Interferograms**  
The **bias terms** for the desired interferograms **δ(i,i+n+1)** are estimated using:  

$$
\delta_{(i,i+n+1)} = a_n \sum_{t=i}^{i+n} \delta_{(t,t+1)}
$$  

where:  
- **δ(i,i+n+1)** is the estimated bias term.  
- **a_n** is the calibration parameter from step 3.  
- **δ(t,t+1)** are the bias terms for the base interferograms.  

---

### **3️⃣ Correction of Interferograms**  
Using the estimated bias terms, the interferograms are **corrected** as follows:  

$$
\varphi_{(i,i+n+1)}^c = \varphi_{(i,i+n+1)} - \delta_{(i,i+n+1)}
$$  

where:  
- **φ(i,i+n+1)** is the original interferogram.  
- **φ(i,i+n+1)^c** is the **corrected interferogram**.  

---

### **4️⃣ Outputs**  
✔ **Corrected Interferograms** are saved in **GeoTIFF format** under the `GEOC` directory in the `output_path`.  
✔ Files are **organized by temporal baseline**.  

📂 **Output Directory Structure:**  
```bash
📂 output_path/
    ├── 📂 GEOC/
    │      ├── 20180512_20180518_corrected.tif  # Corrected Interferogram
    │      ├── 20180518_20180524_corrected.tif
    ├── ... (other corrected interferograms)

```

### 📂 Console Output

```bash
estimate_an_values is  no
Using default 'an' values from the config file.
Final value - a1: 0.5
Final value - a2: 0.36
Final value - a3: 0.299
Final value - a4: 0.2476
Reading all ifgs...

Reading all coherence data...

Reading data completed.
Correcting the interferograms...
Writing the corrected interferograms to /work/scratch-pw2/earyma/GEOC
Progress: [================================================= ] 99%
All corrected interferograms have been written to disk.

```
