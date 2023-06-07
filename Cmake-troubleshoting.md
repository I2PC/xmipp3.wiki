Typing `cmake --version` or trying to compile Xmipp appears:

**_cmake: libstdc++.so.6: version `GLIBCXX_3.4.30' not found (required by cmake)_**  (or similar)

That appears in new versions of Cmake with older versions of the enviroment Scipion created with gcc-10.
To solve it you may add the path of the conda lib in the LD_LIBRARY_PATH writing the next line in the .bashrc file:

`export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/:$LD_LIBRARY_PATH:/home/host/anaconda2/lib`

To avoid that the new Cmake tryies to read older copiled *.os files.

Could be also necessary to add _/usr/lib/x86_64-linux-gnu/_ ad the begining of the LD_LIBRARY_PATH.