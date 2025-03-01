#  PhaseBias_03_calibration_pars.py

This script estimates the **calibration parameters (a_n)** using the loop closures calculated in the previous step.

## 🔹 Overview
The calibration parameters **a_n** are estimated by computing the ratio between:
- The long-term loop closure of the interferogram of interest.
- The long-term loop closure for the **base interferogram**.

### 📌 Formula:

$$
a_n = \frac{\left| \varphi(i,i+l) - \sum_{t=i}^{i+l} \varphi(t,t+1+n) \right|_{2\pi}}
{\left| \varphi(i,i+l) - \sum_{t=i}^{i+l} \varphi(t,t+1) \right|_{2\pi}}
$$


where:
- **φ(i,i+l)**: Long-term interferogram connecting epoch **i** to **i+l**.
- **φ(t,t+1)**: Base interferogram (short-term reference).
- **φ(t,t+1+n)**: Short-term interferogram to be corrected using **a_n**.

---

## 📂 Input Data
This script requires the following **input data**:

1. **Loop closures** from the previous step.
   - Example: *216-6, 216-12, and 216-18* for **6-day acquisition intervals**.

2. **Long-term interferogram length** (e.g., **216 days**).
   - This should be specified at the beginning of the script.

3. **Number of a_n parameters to estimate** (`num_a` in `config.txt`).
   - `num_a = 2` → Estimates **a1 and a2** (used for **12-day & 18-day corrections**).
   - `num_a = 3` → Estimates **a1, a2, and a3** (for correcting **longer interferograms**).

---

## 📤 Outputs

### ✅ **1. Mean a_n Values**
- The script calculates **mean a_n values** averaged over time.
- These values are stored in **`/Data/an.txt`** for later use.

**Example Console Output:**
```bash
Reading all coherence data... 
Reading coherence data completed.

Reading all loop closures...
Reading loop closures completed.

Final mean value for a(1) is 0.536795
Final mean value for a(2) is 0.350136
Final mean values written to /work/scratch-pw2/earyma/Data/an.txt.

```
📌 The values in an.txt can be used in later steps if the user chooses.


