In an IPython Notebook:
```python
In [1]:
cd 'C:/Users/admin/Documents/GitHub/tsphot/'

In [2]:
from __future__ import print_function
import os
import read_spe
import matplotlib.pyplot as plt
%matplotlib inline

In [3]:
file_path = 'D:/synced_to_White_Dwarf_Archive/20140629/SDSS_J160036.83+272117.8'
file_name = 'SDSS_J160036.83+272117.8.spe'
file_full = os.path.join(file_path, file_name)
spe = read_spe.File(file_full)

In [4]:
(frame, metadata) = spe.get_frame(-1)
print(metadata)
plt.imshow(frame)
```

TODO: Show how to use python introspection tools (tab-completion, dir(), help(), ?, ??) to examine attributes of SPE file such as header metadata for byte offsets and and footer metadata for XML.