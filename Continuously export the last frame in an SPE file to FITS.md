# Purpose
Continuously export the last frame in an SPE file to FITS for autoguiding.

# IPython notebook
Follow this IPython notebook:  
[continuously_export_last_spe_frame_to_fits.ipynb](http://nbviewer.ipython.org/gist/ccd-admin/7d98aeb4e2994e8fe778)

# Notes
- Do not use this script for exporting from SPE to FITS. Use the "Export Data..." button in LightField then modify the FITS headers after export. The absolute timestamp in the SPE metadata XML footer is required for absolute timings. This script uses the file creation time as a temporary substitute for the absolute timestamp.