This plot will appear on my PhD thesis. Coming soon.

```python
import PypersPlots as pp
import extractor as ext
import os

def epsPlot(d,ax,num):
    lsdir = os.listdir(d)
    for item in lsdir:
        if item.startswith("beta0p2"):
            x,y = ext.dataExtract2col(d + item)
            if item.endswith("eps1e-2.dat"):
                k1, = ax.loglog(x,y,'k',ls='-')
            if item.endswith("eps1e-4.dat"):
                k2, = ax.loglog(x,y,'k',ls=':')
            if item.endswith("eps1e-8.dat"):
                k3, = ax.loglog(x,y,'k',ls='--')
        if item.startswith("beta0p4"):
            x,y = ext.dataExtract2col(d + item)
            if item.endswith("eps1e-2.dat"):
                k4, = ax.loglog(x,y,'r',ls='-')
            if item.endswith("eps1e-4.dat"):
                ax.loglog(x,y,'r',ls=':')
            if item.endswith("eps1e-8.dat"):
                ax.loglog(x,y,'r',ls='--')
        if item.startswith("beta0p8"):
            x,y = ext.dataExtract2col(d + item)
            if item.endswith("eps1e-2.dat"):
                k5, = ax.loglog(x,y,'b',ls='-')
            if item.endswith("eps1e-4.dat"):
                ax.loglog(x,y,'b',ls=':')
            if item.endswith("eps1e-8.dat"):
                ax.loglog(x,y,'b',ls='--')
    if num == 1:
        return k1,k2,k3
    elif num == 2:
        return k1,k4,k5

dir1 = "/dir/to/kernel1/data/"
dir2 = "/dir/to/kernel2/data/"

fig, [ax1, ax2] = pp.initPlot(ncols=2,shareY=True,txtw=369.88582)
k1 = epsPlot(dir1,ax1, 1)
k2 = epsPlot(dir2,ax2, 2)
ax1.legend([k1[0], k1[1], k1[2]], [r"$\varepsilon = 10^{-2}$", r"$\varepsilon = 10^{-4}$", r"$\varepsilon = 10^{-8}$"], loc=1, fontsize=8)
ax2.legend([k2[0], k2[1], k2[2]], [r"$\beta = 0.2$", r"$\beta = 0.4$", r"$\beta = 0.8$"], loc=1, fontsize=8)
pp.decor(ax1, ylim=(1e-6,1.), ylabel=r"$j_{\nu} c / e^{2} \nu_{g}$", xlabel=r"$\mathcal{X}$",xlim=(0.1,2e2), tlabs=8)
pp.decor(ax2, ylim=(1e-6,1.), xlim=(0.08,1e2), xlabel=r"$\mathcal{X}$", tlabs=8)
pp.printer(fig, 'epsandkern')
```
![](https://github.com/altjerue/PypersPlots/blob/master/README_figs/epsandkern.png)