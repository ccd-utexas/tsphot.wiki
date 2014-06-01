In an IPython Notebook:
```

# Until the tsphot is a package, cd to the script directory
script_path = "/Users/harrold/Documents/GitHub/ccd-utexas/tsphot/"
file_path = "/Users/harrold/Downloads/test_tsphot/lightfield/"
file_name = "test_lightbox_10s 2014-05-20 21_56_08.spe"
spath = os.path.join(script_path, script_name)
fpath = os.path.join(file_path, file_name)


cd "$script_path"

import numpy as np
import photutils
import read_spe
import matplotlib.pyplot as plt
%matplotlib inline

spe = read_spe.File(fpath)
