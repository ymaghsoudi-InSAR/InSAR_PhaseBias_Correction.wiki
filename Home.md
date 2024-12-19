Welcome to the InSAR_PhaseBias_Correction wiki!
Installation
This section guides you through the installation process for the required Python modules to run the scripts in this repository.

Prerequisites
Ensure you have the following installed:

Python 3.8 or later
GDAL library
Required Python Modules
The following Python modules are required to run the scripts:

os (standard library)
re (standard library)
datetime (standard library)
numpy
pickle (standard library)
glob (standard library)
configparser (standard library)
warnings (standard library)
matplotlib
scipy
osgeo (GDAL Python bindings)
In addition, the repository relies on custom modules located in the bin directory:

bin.multilook_w
bin.read_orig_ifgs_coh
bin.circular_mean_var
bin.generate_ifgs_from_epochs
bin.resample
bin.ifg_cc_totif
Installation Steps
Clone this repository:

bash
Copy code
git clone https://github.com/YourUsername/InSAR_PhaseBias_Correction.git
cd InSAR_PhaseBias_Correction
Create a Python virtual environment (optional but recommended):

bash
Copy code
python3 -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
Install the required Python modules:

bash
Copy code
pip install numpy matplotlib scipy
pip install gdal
Verify that all modules are installed:

bash
Copy code
python -c "import numpy, matplotlib, scipy, osgeo"
