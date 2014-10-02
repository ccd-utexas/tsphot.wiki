Prototype module for autoguiding.

**Note:** As of 2014-09-29, do not use this script for exporting from SPE to FITS. Use the "Export Data..." button in LightField then modify the FITS headers after export. The absolute timestamp in the SPE metadata XML footer is required for absolute timings. This script uses the file creation time as a temporary substitute for the absolute timestamp.

TODO:
- When read_spe is a package, there's no need to cd to GitHub/tsphot in order to import read_spe.
- When tsphot is a package, there's no need to cd to GitHub/tsphot at all.
- Make this into a top-level script within read_spe.
- Check for temp directory: http://stackoverflow.com/questions/847850/cross-platform-way-of-getting-temp-directory-in-python

In an IPython notebook:
```python
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot'

In [2]:
# Standard libraries.
from __future__ import print_function, division, absolute_import
import os
import sys
import time
import shutil
import tempfile
import traceback
import datetime as dt
# Installed packages.
from astropy.io import fits
# Local modules.
import read_spe

In [3]:
# Note: Change fdir_spe and fname_spe to your data directory and file name.
fdir_spe   = os.path.abspath(r'D:\synced_to_White_Dwarf_Archive\20140629\SDSS_J160036.83+272117.8')
fname_spe  = 'SDSS_J160036.83+272117.8.spe'
fpath_spe  = os.path.join(fdir_spe, fname_spe)
fdir_fits = os.path.join(tempfile.gettempdir(), 'Guide82')
if not os.path.exists(fdir_fits):
    os.makedirs(fdir_fits)
fname_fits_writing = 'temp_WRITING.fits'
fpath_fits_writing = os.path.join(fdir_fits, fname_fits_writing)
fname_fits = 'temp.fits'
fpath_fits = os.path.join(fdir_fits, fname_fits)
if not os.path.isfile(fpath_spe):
    raise IOError(("File does not exist: {fpath_spe}").format(fpath_spe=fpath_spe))
print(("INFO:\n"+
       "SPE file:\n"+
       "{fs}\n"+
       "FITS file for writing:\n"+
       "{ffw}\n"+
       "FITS file:\n"+
       "{ff}").format(fs=fpath_spe, ffw=fpath_fits_writing, ff=fpath_fits))

In [4]:
def write_last_frame_to_fits(fpath_spe, fpath_fits, pixscale=0.36, orient='UPPER_LEFT'):
    """Write the last frame of an SPE file to FITS format.

    Parameters
    ----------
    fpath_spe : string
        Absolute path to SPE file.
    fpath_fits : string
        Absolute path to temporary FITS file.
    pixscale : {0.36}, float, optional
        Plate scale (arcsec/superpixel).
        Default value 0.36 arcsec/superpix is for ProEM 1024B at Cassegrain focus on McDonald 2.1m.
    orient : {'UPPER_LEFT', 'LOWER_LEFT', 'UPPER_RIGHT', 'LOWER_RIGHT'}, string, optional
        Location of pixel (0, 0) to match frame orientation for North-up, East-left.
        Default value of (0, 0) in 'UPPER_LEFT' is for ProEM 2014B with default LightField settings.
    
    Returns
    -------
    None
    
    Notes
    -----
    - The default for DS9 is to display (0, 0) in lower left.
    - If DS9 has temp.fits open, DS9 locks the file from being written to.
    - Do not use the file creation time for your final reductions.
      Use the timestamp from the SPE metadata XML footer, which is created after clicking "Stop".
    """
    # Open SPE, load frame.
    spe_ctime = os.path.getctime(fpath_spe)
    spe = read_spe.File(fpath_spe)
    (frame, metadata) = spe.get_frame(-1)
    orient_options = ['UPPER_LEFT', 'UPPER_RIGHT', 'LOWER_LEFT', 'LOWER_RIGHT']
    if orient not in orient_options:
        raise IOError(("Invalid argument for orient:\n" +
                       "Given: orient = {orient}\n" +
                       "Valid options: {orient_options}").format(orient=orient, orient_options=orient_options))
    # Construct FITS file in memory.
    hdu = fits.PrimaryHDU(frame)
    hdulist = fits.HDUList([hdu])
    prihdr = hdulist[0].header
    fctime = dt.datetime.utcfromtimestamp(spe_ctime).isoformat()
    prihdr['FCTIME']   = (fctime,
                          'SPE file creation time (UTC, ISO 8601)')
    fctimeux = spe_ctime
    prihdr['FCTIMEUX'] = (fctimeux,
                          'SPE file creation time (Unix time)')
    framenum = metadata['frame_tracking_number']
    prihdr['FRAMENUM'] = (framenum,
                          'Frame tracking number. FRAMENUM >= 1')
    expstart = metadata['time_stamp_exposure_started'] / 1.0E6
    prihdr['EXPSTART'] = (expstart,
                          'Time (s) from "Run Inf"/"Acquire" to exp start')
    expend = metadata['time_stamp_exposure_ended'] / 1.0E6
    prihdr['EXPEND']   = (expend,
                          'Time (s) from "Run Inf"/"Acquire" to exp end')
    exptime = expend - expstart
    prihdr['EXPTIME']  = (exptime,
                          'Exposure time (s). EXPTIME = EXPEND - EXPSTART')
    prihdr['PIXSCALE'] = (pixscale,
                          'Plate scale (arcsec/superpixel)')
    prihdr['ORIENT']   = (orient,
                          'Location of pixel (0,0) to display N-up, E-left')
    # Write FITS file, overwriting if exists. Close FITS and SPE files.
    with open(fpath_fits, 'wb') as fobj:
        hdulist.writeto(fobj, clobber=True)
    hdulist.close()
    spe.close()
    return None

In [5]:
sleep_time = 1 # seconds
stop_msg  = ("INFO: To stop program, hit Ctrl-C\n"+
             "If in IPython Notebook, click `Interrupt Kernel`.")
sleep_msg = ("INFO: Sleeping for {num} seconds between iterations.").format(num=sleep_time)
print(stop_msg)
print(sleep_msg)

In [6]:
# Note: If DS9 has temp.fits open, DS9 locks the file from being written to.
write_fits = None
while True:
    # Check the SPE file size for later comparison.
    fsize_spe_new = os.path.getsize(fpath_spe)
    # On the first iteration, always write out a new FITS file...
    if write_fits is None:
        write_fits = True
    # ...otherwise check that a new FITS file should be written out.
    else:
        # If LightField wrote to the SPE file, and if temp.fits does not exist,
        # write out a new FITS file...
        # Note: This script will not proceed past this point unless FITS file is deleted (i.e. by Guide82).
        if fsize_spe_old < fsize_spe_new:
            print("INFO: SPE file size has increased as of {dt_now}.".format(dt_now=dt.datetime.now()))
            if not os.path.isfile(fpath_fits):
                print("INFO: FITS file has been deleted. Writing new FITS file.")
                write_fits = True
            else:
                print(("WARNING: FITS file exists. Not writing new FITS file:\n" +
                       "{ff}").format(ff=fpath_fits),
                       file=sys.stderr)
                write_fits = False
        # ...otherwise do nothing.
        else:
            write_fits = False
    # Write to a temporary file then move as an atomic operation to prevent
    # file access conflicts with Guide82. Only update SPE file size if successful.
    if write_fits:
        try:
            write_last_frame_to_fits(fpath_spe=fpath_spe,
                                     fpath_fits=fpath_fits_writing)
            shutil.move(src=fpath_fits_writing, dst=fpath_fits)
            print(("INFO: FITS file updated at {dt_now}. FITS file:\n"+
                   "{ff}").format(dt_now=dt.datetime.now(),
                                  ff=fpath_fits))
            fsize_spe_old = fsize_spe_new
        except (WindowsError, IOError):
            (exc_type, exc_value, exc_traceback) = sys.exc_info()
            print(exc_type, file=sys.stderr)
            print(exc_value, file=sys.stderr)
            traceback.print_tb(exc_traceback, file=sys.stderr)
            print(("WARNING: A program may have locked the FITS file.\n"+
                   "Close the program (e.g. DS9) to allow writing to the FITS file.\n"+
                   "FITS file was not updated:\n"+
                   "{ff}").format(ff=fpath_fits),
                  file=sys.stderr)
    # Reset write_fits flag then sleep.
    write_fits = False
    time.sleep(sleep_time)
```