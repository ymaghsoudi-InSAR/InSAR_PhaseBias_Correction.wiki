# Running the Scripts for Phase Bias Correction  

This guide provides step-by-step instructions on how to run the scripts in this repository using the **test dataset**. Each script's purpose, expected inputs, and sample outputs are provided for reference.

---

## 📌 PhaseBias_01_Read_Data.py  

The first script in the pipeline, **`PhaseBias_01_Read_Data.py`**, automates the process of **retrieving wrapped interferograms and coherence data** from either:
- The **COMET-LiCS web portal** (if `LiCSAR_data = yes`).
- A **local root path** specified in the `config.txt` file.

---

### 🔹 Input Data Requirements
Before running this script, ensure your input data is structured correctly according to what is mentioned in the **[Data Preparation](https://github.com/ymaghsoudi-InSAR/wiki/Data-Preparation)** page.

---

### 🔹 Files Processed
The script extracts **two main file types**:

1. **Wrapped Phase Files** (`.geo.diff_pha.tif`)  
   - Stores the **wrapped interferometric phase** (values range from **-π to +π** radians).  
   
2. **Coherence Files** (`.geo.cc.tif`)  
   - Stores the **coherence values** (values range from **0 to 255**, where **higher values indicate better signal quality**).  

---

### 🔹 Output Files
After running the script, the following files will be **generated in the `Data/` directory** under the `output_path`:

| **File** | **Description** |
|----------|---------------|
| `All_ifgs_start_end.pkl` | Pickle file containing all interferograms available between the start and end dates. |
| `All_coh_start_end.pkl` | Pickle file containing all coherence data available between the start and end dates. |
| **Summary Report** | A text output detailing the number of available interferograms and missing data for different temporal baselines. |

---

## ✅ Example Execution  

With the following **example configuration (`config.txt`)**:

```ini
root_path = /gws/nopw/j04/nceo_geohazards_vol1/public/LiCSAR_products/82/082D_05125_020000/
output_path = /work/scratch-pw2/earyma
LiCSAR_data = yes
frame = 082D_05125_020000
start = 20170522
end = 20210501
interval = 6
nlook = 1

```

You can run the script using:

```ini
python PhaseBias_01_Read_Data.py

```

## 📜 Example Console Output

Below is a **sample console** output when running the script:

```ini
Root Path: /gws/nopw/j04/nceo_geohazards_vol1/public/LiCSAR_products/82/082D_05125_020000/
Output Path: /work/scratch-pw2/earyma
Frame: 082D_05125_020000
Start Date: 20170522
End Date: 20210101
Interval: 6
nlook: 1
LiCSAR_data: yes

Reading data from the path: /gws/nopw/j04/nceo_geohazards_vol1/public/LiCSAR_products/82/082D_05125_020000/interferograms/
Reading wrapped phases: [==================================================] 100%
Finished reading all interferograms.
Reading coherence data: [==================================================] 100%
Finished reading all coherence data.

--------------------------------------------
📊 **Report on the number of IFGs and missing IFGs per category:**
--------------------------------------------

6-days:      Number of IFGs: 227   Missing IFGs: 13
12-days:     Number of IFGs: 225   Missing IFGs: 14
18-days:     Number of IFGs: 225   Missing IFGs: 13
24-days:     Number of IFGs: 224   Missing IFGs: 13
30-days:     Number of IFGs: 222   Missing IFGs: 14
36-days:     Number of IFGs: 221   Missing IFGs: 14
42-days:     Number of IFGs: 220   Missing IFGs: 14
48-days:     Number of IFGs: 219   Missing IFGs: 14
54-days:     Number of IFGs: 218   Missing IFGs: 14
60-days:     Number of IFGs: 217   Missing IFGs: 14
66-days:     Number of IFGs: 216   Missing IFGs: 14
72-days:     Number of IFGs: 216   Missing IFGs: 13
...
354-days:    Number of IFGs: 172   Missing IFGs: 10
360-days:    Number of IFGs: 172   Missing IFGs: 9

```

## 🏁 Next Steps

Once the data has been successfully read and stored, you can proceed to the next step:
👉 [PhaseBias_02_Loop_Closures.py](https://github.com/ymaghsoudi-InSAR/wiki/PhaseBias_02_Loop_Closures)

