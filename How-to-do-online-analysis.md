How to reduce data for online analysis. This is a quick hack as of 2014-05-25.
```
In [1]:
script_path = 'C:/Users/admin/Documents/GitHub/tsphot/do_spe_online.py'
file_path = 'D:/sync_to_White_Dwarf_Archive/20140525/SDSSJ1618+3854/'
file_name = 'SDSSJ1618+3854.spe'

In [2]:
cd "$file_path"

In [3]: 
import os
fpath = os.path.join(file_path, file_name)
%run "$script_path" --fpath "$fpath" -v
```