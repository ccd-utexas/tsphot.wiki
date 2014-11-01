Prototype module for autoguiding.

Follow this IPython notebook:
[continuously_write_last_spe_frame_to_fits.ipynb](http://nbviewer.ipython.org/gist/ccd-admin/9cacde1b76ef1a7c53de)

**Note:** Do not use this script for exporting from SPE to FITS. Use the "Export Data..." button in LightField then modify the FITS headers after export. The absolute timestamp in the SPE metadata XML footer is required for absolute timings. This script uses the file creation time as a temporary substitute for the absolute timestamp.

TODO:
- When read_spe is a package, there's no need to cd to GitHub/tsphot in order to import read_spe.
- When tsphot is a package, there's no need to cd to GitHub/tsphot at all.
- Make this into a top-level script within read_spe.
- Check for temp directory: http://stackoverflow.com/questions/847850/cross-platform-way-of-getting-temp-directory-in-python