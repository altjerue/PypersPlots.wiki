The following example corresponds to data obtained from 1D internal shocks simulations. For more info see to our [paper](https://arxiv.org/abs/1612.06383).

``` python
import numpy as np
import PypersPlots as pp
import extractor as ext
from matplotlib.offsetbox import AnchoredText
from matplotlib.patheffects import withStroke
N = 150
data = "sL_sR_T.dat"
fname = data.split(".")[0]
sL, sR, TFS = ext.dataExtract3col(data, N)
sL, sR, TRS = ext.dataExtract3col(data, N, cols=(0,1,3))
fig, grid = pp.initGrid(ncols=2,cbmode="single",fscale=1.25)
for ax, T, title in zip(grid, [TFS, TRS], ['FS', 'RS']):
    CM = pp.theGradient(ax, sL, sR, T, (1.0, 5e2),LNorm=True)
    at = AnchoredText(title, loc=4, prop=dict(size=12),
                      pad=0., borderpad=0.5,
                      frameon=False)
    at.txt._text.set_path_effects([withStroke(foreground="w", linewidth=2)])
    ax.add_artist(at)
grid.axes_llc.set_xticks(range(-5,3))
CB = pp.setColorBar(CM,fig,grid.cbar_axes[0],cblabel=r"$\mathcal{L}$",log=True, subs=[1.,3.,5.])
pp.decor(grid[0],xlabel=r"$\mathcal{X}$",ylabel=r"$\mathcal{Y}$")
pp.decor(grid[1],xlabel=r"$\mathcal{X}$")
pp.printer(fig,'gradient')
```
![](https://github.com/altjerue/PypersPlots/blob/master/README_figs/sL_sR_T.png)