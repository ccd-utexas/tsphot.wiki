# Purpose
Extract frames from an SPE file that LightField cannot open.

# IPython notebook
Follow this IPython notebook:  
[export_corrupted_spe_to_fits.ipynb](http://nbviewer.ipython.org/gist/ccd-admin/742376a776ff2510e1b0)

# Notes
- Because the file is probably missing its XML footer, the file creation time is used as the absolute timestamp. On the data acquisition machine, the file creation time is usually 0.02 seconds before the absolute timestamp stored by LightField in the XML footer. However, the file creation time is only preserved on the original data acquisition machine, not on any machine that the file is copied to (i.e. Lonestar or your local machine).
- Before using these timestamps from these FITS files in your lightcurve, check that the absolute timestamp from the file creation time when truncated to an integer second matches the timestamp in the filename (from LightField naming options). The timestamp of the start of the exposure of the first FITS file is then the next integer second after the file creation time.