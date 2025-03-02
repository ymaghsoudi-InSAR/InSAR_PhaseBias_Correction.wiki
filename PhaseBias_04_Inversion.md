# 🌀 PhaseBias_04_Inversion.py

This script estimates **phase bias terms** for the base interferograms using short-term loop closures as input. The bias terms derived in this step serve as the foundation for **correcting other short-term interferograms**.

---

## ⚙ Workflow

## **1️⃣ Input Requirements**
🔹 **Short-term loop closures** (from **`PhaseBias_02_Loop_Closures.py`**).  
🔹 **Configuration parameters** (e.g., thresholds, smoothing settings) from `config.txt`.  

---

### **2️⃣ Masking Noisy Loop Closures**
✔ A **moving average** is applied to account for seasonal fluctuations.  
✔ A **circular moving average** (mean of complex values over time) is computed for each pixel.  
✔ The **distance of each loop closure from the moving average** is calculated:  
   - If this distance exceeds a **threshold (2σ)**, it is masked as noisy.  
   - The **circular standard deviation (σ)** is computed using the **von Mises distribution** (circular normal distribution).  

📌 **Illustration of Loop Closure Time-Series Masking**  
The following figure demonstrates **two example loop closure time-series**, showcasing how the algorithm effectively masks **outlier loop closures**.  
This approach ensures **phase wrapping issues** are handled properly, leading to **more accurate loop closure measurements**:

<p align="center">
  <img src="https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/blob/main/images/loop_closure_time_series.png" alt="Loop Closure Time-Series Masking" width="600">
</p>
 
✔ Masked loop closures, denoted as **Δφᵣ(i,i+2) and Δφᵣ(i,i+3)**, serve as **primary observations** for phase bias estimation.

---

### **3️⃣ Inversion**  

The phase bias estimation follows an **empirical mitigation strategy** (Maghsoudi et al., 2022), using **refined loop closures** to estimate unknown phase bias terms in short-term interferograms. Since the system is underdetermined, we incorporate **linear constraints** that relate biases in longer and shorter interferograms, making the system solvable through **least squares inversion**. To account for missing interferograms, **temporal smoothing constraints** are applied, ensuring bias terms evolve consistently over time. The final phase bias estimates combine both **directly estimated** and **interpolated** bias terms for complete correction.  


✔ **First Inversion (Without Temporal Smoothing)**  
   - Estimates bias terms that can be directly corrected from observed loop closures.  
   - Provides an initial solution based on available loop closure data.  

✔ **Second Inversion (With Temporal Smoothing)**  
   - Introduces **temporal smoothing constraints** to estimate bias terms **not directly derivable** from loop closures.  
   - Ensures that bias terms evolve **consistently over time**, filling in gaps due to missing data.  

✔ **Combining Results**  
   - The bias terms from the **first inversion** are **merged** with those from the **second inversion**, ensuring a complete estimation of phase biases.

---

## **4️⃣ Output Files**
📌 **Phase Bias Terms:**  
✔ `X_base_ifgs_biases.npy` – Stores estimated phase bias terms for base interferograms.  
✔ Saved in: `Data/` directory (under `output_path` from `config.txt`).  


## 🖥 **Console Output Example**
```bash
estimate_an_values is  no
Using default 'an' values from the config file.
Final values - a1: 0.5, a2: 0.36
Reading all ifgs...
Reading ifgs completed.

Reading all coherence data...
Reading coherence data completed.

Reading all loop closures...
Reading loop closures completed.
Extracting the required interferograms (up to 3 epochs), and the corresponding loop closures for inversion...
Masking noisy loop closures using circular moving average and standard deviation of the loop closures in time:

Calculating the moving average for 12 loop closures, followed by masking noisy loop closures...
This may take a while, as it depends on the number of loops and the size of your dataset.

Calculating the moving average for 18 loop closures, followed by masking noisy loop closures...
This may take a while, as it depends on the number of loops and the size of your dataset.

Masking of noisy loop closures is completed.
Preparing the design matrix and observation vector for the inversion step...

Starting the first inversion (without temporal smoothing constraints).
This step estimates the bias terms that can be corrected based on observed loop closures.
Progress: [================================================= ]99%
First inversion (without temporal smoothing constraints) completed.

Starting the second inversion (with temporal smoothing constraints).
This step estimates all bias terms, including those that cannot be corrected, using temporal smoothing constraints.
Progress: [================================================= ]99%
Second inversion (with temporal smoothing constraints) completed.

Inversion process completed. Results saved to: /work/scratch-pw2/earyma/Data/X_base_ifgs_biases.npy

```
---
## 🏁 Next Steps
After solving for the bias terms, you can proceed to the next step:
👉 [PhaseBias_05_Correction.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_05_Correction.py) to correct the interferograms for the bias.