# Installing qdelaunay on unix/mac

* Go to [www.qhull.org/download/](http://www.qhull.org/download/) and download the latest unix source code file (currently "Qhull 2012.1 for Unix"). 
* Open a terminal and `cd` to your download directory
* `tar xzvf qhull-2012.1-src.tgz`
* `cd qhull-2012.1`
* `make`
* The qdelaunay executable should now be in `qhull-2012.1/bin/qdelaunay`. Make sure this executable is in your PATH (put `export PATH=$PATH:path/to/qhull-2012.1/bin` in your `~/.bashrc` or similar). 

Done