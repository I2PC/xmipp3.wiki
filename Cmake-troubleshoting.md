Typing `cmake --version` or trying to compile Xmipp appears:

**_cmake: libstdc++.so.6: version `GLIBCXX_3.4.30' not found (required by cmake)_**  (or similar)

That appears in new versions of Cmake with older versions of the enviroment Scipion created with gcc-10.
To solve it you may add the path of the conda lib in the LD_LIBRARY_PATH to avoid that the new Cmake tryies to read older copiled *.so files. 
Write the next line in the .bashrc file:

`export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/:$LD_LIBRARY_PATH`

Could be also necessary to add _/path/To/Conda/lib_ at the begining of the LD_LIBRARY_PATH.

`export LD_LIBRARY_PATH=/usr/lib/x86_64-linux-gnu/:/path/To/Conda/lib:$LD_LIBRARY_PATH`

