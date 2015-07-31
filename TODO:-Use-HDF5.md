As of 2015-07-31, the develop branch of `tsphot` loads all data into memory (RAM), calibrates it (bias, dark, flat), and reduces it (extracts light curves). This is a problem because:
* Memory consumption can compete with LightField's memory requirements on the data acquisition computers (argosdev, argosdev2).
* Loading all data into memory slows down iterative frame removal. The entire data set needs to be loaded into memory again in order to omit 5 frames due to clouds.

A solution to this problem is to use a on-disk file format that has random access (i.e. access data by index) and has fast input/output (e.g. using a binary tree). HDF5 is a popular cross-platform format for this purpose. Useful books for incorporating HDF5 into `tsphot`:
* Python and HDF5, 2014 (ebook available at UT):  
  * http://site.ebrary.com/lib/utexas/detail.action?docID=10789966
  * http://www.h5py.org/

Other resources:
* Fast start for data analysis with python: Python For Data Analysis, 2013 (ebook available at UT): http://catalog.lib.utexas.edu/record=b8194049~S29
* Learning Python, 5th ed, 2013 (ebook available at UT): http://catalog.lib.utexas.edu/record=b8725962~S29

Demo of data reduction and analysis: https://github.com/ccd-utexas/tsphot/wiki/Analysis-walkthrough  
This process will need to be scripted in a top-level script (e.g. `main.py`) as part of online analysis.

TODO items:
* Read "Python and HDF5" (above).
* Follow the demo for data reduction and analysis (above).
* Review the code for 'TODO' flags related to HDF5, e.g. https://github.com/ccd-utexas/tsphot/blob/develop/utils.py#L277-L316
* Review issues related to HDF5: e.g. https://github.com/ccd-utexas/tsphot/issues?utf8=%E2%9C%93&q=is%3Aissue+is%3Aopen+hdf5
* The overall pipeline will follow the demo of data reduction and analysis (above). The user will create and save "reduce_config.json" then run `main.py` as a script. The script checks that the hdf5 file exists, creates it if not, and checks whether the frames need to be re-reduced. As the frames are confirmed as being reduced, a csv file of the extraced light curve is checked for whether it needs to be created or modified. It is created as a pandas dataframe and is kept in-memory for displaying online analysis.
* Make test cases for all code using pytest: http://pytest.org/latest/