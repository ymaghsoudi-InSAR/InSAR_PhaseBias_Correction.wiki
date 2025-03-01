# 📌 PhaseBias_02_Loop_Closures.py

This script calculates **loop closures (Δφ)** using the interferograms imported in the first step.

## 🔹 Definition of Loop Closures
Loop closures, Δφ, are calculated for the epochs between `i` and `k` and are defined as:

$$
\Delta\phi_{(i,k)} = \left| \phi_{(i,k)} - \sum_{t=i}^{k} \phi_{(t,t+1)} \right|_{2\pi}
$$

Where:
- **$ \phi_{(i,j)} $**: Represents the phase difference for a pixel in the interferogram formed between epochs $ i $ and $ j $.
- **$ |.|_{2\pi} $**: Indicates that the result is wrapped modulo $ 2\pi $ (i.e., values range from $ -\pi $ to $ \pi $).


### 🔹 Key Information
- **Nonzero loop closure** is primarily associated with changes in the **scattering and electrical properties** of the ground surface due to spatial filtering/multilooking.
- The calculated loop closures are based on the **minimum temporal-baseline interferograms** defined in the configuration file (parameter: `interval`).
- These may represent:
  - **12-6 and 18-6 closures** (or 24-12 closures), **Δφ_(i,i+2)**
  - **18-6 and 36-12 closures**, **Δφ_(i,i+3)**  
  The distinction depends on whether the base interferograms are **6-day** or **12-day intervals**.

---

## 📂 Outputs
The script generates the following files:

| **Output File** | **Description** |
|---------------|----------------|
| `All_loops_start_end.pkl` | Dictionary storing calculated loop closures. |
| **Report Summary** | Provides statistics on the number of generated and missing loop closures. |

📌 **All output files are stored in:**  
📁 `Data/` **under the `output_path` defined in `config.txt`.**

---

## 🚀 Usage
1. Ensure the interferograms from the first script (`PhaseBias_01_Read_Data.py`) are available.
2. Run the script using the following command:

```ini
python PhaseBias_02_Loop_Closures.py

```

## 📊 Example Console Output
Below is an example of the script execution using the test dataset:

Calculating all 6, 12, and 18 loop closures.
Progress: [==================================================] 100%
Finished calculating the loop closures.

=== Loop Closure Report ===
Loop Closure 12 - 6: Generated = 220, Missing = 19
Loop Closure 18 - 6: Generated = 214, Missing = 24

=== Loop Closure Report for Long-interval Loop Closures ===
Loop Closure 204 - 6: Generated = 79
Loop Closure 204 - 12: Generated = 128
Loop Closure 210 - 6: Generated = 76
Loop Closure 216 - 6: Generated = 73
Loop Closure 216 - 12: Generated = 124
Loop Closure 216 - 18: Generated = 150
Loop Closure 216 - 24: Generated = 162
Loop Closure 222 - 6: Generated = 70
Loop Closure 228 - 6: Generated = 67
Loop Closure 228 - 12: Generated = 120
Loop Closure 234 - 6: Generated = 64
Loop Closure 234 - 18: Generated = 145
Loop Closure 240 - 6: Generated = 62
Loop Closure 240 - 12: Generated = 117
Loop Closure 240 - 24: Generated = 157
Loop Closure 246 - 6: Generated = 60
Loop Closure 252 - 6: Generated = 58
Loop Closure 252 - 12: Generated = 114
Loop Closure 252 - 18: Generated = 140
Loop Closure 258 - 6: Generated = 56
Loop Closure 264 - 6: Generated = 54
Loop Closure 264 - 12: Generated = 111
Loop Closure 264 - 24: Generated = 152
Loop Closure 270 - 6: Generated = 52
Loop Closure 270 - 18: Generated = 135
Loop Closure 276 - 6: Generated = 50
Loop Closure 276 - 12: Generated = 108
Loop Closure 282 - 6: Generated = 48
Loop Closure 288 - 6: Generated = 46
Loop Closure 288 - 12: Generated = 105
Loop Closure 288 - 18: Generated = 130
Loop Closure 288 - 24: Generated = 147
Loop Closure 294 - 6: Generated = 44
Loop Closure 300 - 6: Generated = 42
Loop Closure 300 - 12: Generated = 102
Loop Closure 306 - 6: Generated = 40
Loop Closure 306 - 18: Generated = 125
Loop Closure 312 - 6: Generated = 38
Loop Closure 312 - 12: Generated = 99
Loop Closure 312 - 24: Generated = 142
Loop Closure 318 - 6: Generated = 36
Loop Closure 324 - 6: Generated = 34
Loop Closure 324 - 12: Generated = 96
Loop Closure 324 - 18: Generated = 120
Loop Closure 330 - 6: Generated = 32
Loop Closure 336 - 6: Generated = 30
Loop Closure 336 - 12: Generated = 93
Loop Closure 336 - 24: Generated = 137
Loop Closure 342 - 6: Generated = 28
Loop Closure 342 - 18: Generated = 115
Loop Closure 348 - 6: Generated = 26
Loop Closure 348 - 12: Generated = 90
Loop Closure 354 - 6: Generated = 24
Loop Closure 360 - 6: Generated = 23
Loop Closure 360 - 12: Generated = 88
Loop Closure 360 - 18: Generated = 111
Loop Closure 360 - 24: Generated = 133

## 🏁 Next Steps
Once the loop closures are successfully computed, you can proceed to the next step:
👉 [PhaseBias_03_calibration_pars.py](https://github.com/ymaghsoudi-InSAR/InSAR_PhaseBias_Correction/wiki/PhaseBias_03_calibration_pars)