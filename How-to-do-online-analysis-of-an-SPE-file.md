How to reduce data for online analysis. This is a quick hack as of 2014-05-25.

TODO:
- When read_spe is a package, there's no need to cd to GitHub/tsphot in order to import read_spe.
- When tsphot is a package, there's no need to cd to GitHub/tsphot at all.
- Make this into a top-level script within tsphot.

On argos-dev2, start an IPython Notebook from a Windows PowerShell:
```
> ipython notebook
```

Execute the following within the IPython Notebook (replace your data paths):
```python
In [1]:
script_path = 'C:/Users/admin/Documents/GitHub/tsphot/main.py'
file_path = 'D:/sync_to_White_Dwarf_Archive/20140525/SDSSJ1618+3854/'
file_name = 'SDSSJ1618+3854.spe'

In [2]:
cd "$file_path"

In [3]: 
import os
fpath = os.path.join(file_path, file_name)
%run "$script_path" --fpath "$fpath" --sleep 20
```
Follow the instructions in the “INFO:” messages for opening Chrome to the plot file pdf:
For the URL, put (also can use File > Open):
file:///D:/sync_to_White_Dwarf_Archive/20140525/SDSSJ1618+3854/lc.pdf