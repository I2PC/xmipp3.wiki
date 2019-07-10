# Xmipp installation

We will deal with four repositories. Thus, in order to have all together we create a directory where to work.  You can place and name this directory as you want, in this tutorial it is **`~/xmipp-bundle`**
```
cd
mkdir xmipp-bundle
cd xmipp-bundle
```
In order to get all the repositories automatically, we can copy the main xmipp script from [here](https://raw.githubusercontent.com/I2PC/xmipp/devel/xmipp) to a new file called xmipp
```
wget https://raw.githubusercontent.com/I2PC/xmipp/devel/xmipp -O xmipp
```
Change file to be executable.
```
chmod a+x xmipp
```

If we want to use Scipion's own libraries (recommended if you will use Xmipp in Scipion), Xmipp needs to know where is Scipion. For this we need to have either `SCIPION_HOME` set in the environ or `<scipion-home>` in the `PATH`.**Skip this to use system's libraries.**

```
export SCIPION_HOME=<scipion-home>
```

Then we are ready to download, compile and install Xmipp in the system by
```
./xmipp all N=8 br=devel
```
where `N=8` means to use 8 processors and `br=devel` means to use the 'devel' branch (change it to `br=master` for production proposes). If `all N` is not specified 8 processors will be used and 'devel' branch.

**Note**: If some program (like `nvcc`) is not visible from your terminal (`which nvcc` returns nothing), but it is visible by Scipion (`$SCIPION_HOME/scipion run which nvcc` returns the nvcc path). Then, you can use Scipion as wrapper to install Xmipp:
```
$SCIPION_HOME/scipion run ./xmipp all N=8 br=devel
```

The new version of Xmipp takes the common libraries (scons, fftw3, openmpi, hdf5, opencv...) from the system. Thus, they need to be installed and declared in the PATH (see [dependencies](https://scipion-em.github.io/docs/docs/scipion-modes/dependencies)).
The installer will provide hints if something needed is not found.

After a while, it should be installed. Therefore, the installer have created the **_src_** and **_build_** directories as follow 
```
   <xmipp_bundle>
      ├── xmipp                   # Main xmipp script
      ├── src                     # Sources directory
      │    ├── xmippCore          # Core of the xmipp                  **git repo**
      │    │     │
      │    │   [ . . . ]          # some coding files and dirs
      │    │
      │    ├── xmippViz           # Vizualization programs (showJ...)  **git repo**
      │    │     │
      │    │   [ . . . ]          # some coding files and dirs
      │    │
      │    ├── xmipp              # EM-reconstruction code of xmipp    **git repo**
      │    │     │
      │    │   [ . . . ]          # some coding files and dirs
      │    │ 
      │    ├── scipion-em-xmipp   # xmipp plugin to scipion            **git repo**
      │          │
      │        [ . . . ]          # some coding files and dirs
      │
      ├── build                   # Compiled files directory
           ├── bin                # Binaries
           │    │
           │  [ . . . ]           # xmipp programs
           │
       [ . . . ]                  # some libs and dirs
           │
           ├── xmipp.bashrc       # bash script to configure the environ
 ```

As Xmipp is installed, we can run any test or program after setting the environ variables by
```
source build/xmipp.bashrc                       # to set the environ
./xmipp test --show                             # to show all program's tests
./xmipp test AngularProjectionMatching          # to run a test
xmipp_reconstruct_significant [some-arguments]  # to run a program
```

## Xmipp plugin

`~/xmipp-bundle/src/scipion-em-xmipp` contains the Xmipp plugin for Scipion and it is outside of Scipion directory. Therefore, Scipion needs to discover it in some way. At this point, there are three options (we assume that the Scipion-v2 is installed in **`~/scipion2`**:
1.  Installing the plugin at Scipion in the devel mode (**recomended**)
    ```
    cd ~/scipion2
    ./scipion installp -p ~/xmipp-bundle/src/scipion-em-xmipp --devel
    ```
    This will create a egg.link in the site-packages to the plugin folder. Thus, you can continue developing in `~/xmipp-bundle/src/scipion-em-xmipp` and getting the updates inside Scipion.

2.  Making a link from the plugin to the python's site-package in scipion
    ```
    ln -s ~/xmipp-bundle/src/scipion-em-xmipp/xmipp3 ~/scipion2/software/lib/python2.7/site-packages/
    ```
or

3.  Adding the path where is the plugin to the PYTHONPATH environ variable. In order to have it in all the sessions, we add the following line to the user's `~/.bashrc`
    ```
    export PYTHONPATH=$PYTHONPATH:~/xmipp-bundle/src/scipion-em-xmipp
    ```

Let's have a look inside the plugin
```
   <xmipp_bundle>
      ├── xmipp
      ├── src
      │    ├── xmippCore 
      │    ├── xmippViz
      │    ├── xmipp
      │    │ 
      │    ├── scipion-em-xmipp  > > > XMIPP PLUGIN < < <  **git repo**
      │          │
      │          ├── convert       # dir with convertings
      │          │
      │          ├── protocols     # dir with all the protocols
      │          │
      │          ├── tests         # dir with all the tests
      │          │
      │          ├── viewers       # dir with all the viewers
      │          │
      │      [ . . . ]  # general code files
      │
      ├── build

 ```
Notice that now all protocols are inside the dedicated directory, as well as the viewers.

> We can set a pyCharm project with the Xmipp as a Scipion plugin. Therefore, open pyCharm and click on `File -> New project` and choose the location `~/xmipp-bundle/src/scipion-em-xmipp`. It's preferable (but not necessary) to choose the python from Scipion as interpreter by navigating to `~/scipion2/software/bin/python2.7` in the interpreter section. Finally, `Create`.

> It's very useful to include the Scipion as a python library to detect the imports from Scipion. To do that, `File -> Settings` and click on the wheel at right of the interpreter field and `show all`. With the python from Scipion selected, we click on the last icon at right (something like a folders tree) and, there, we add the `~/scipion2` directory by the **+** simbol.

## Xmipp software

Scipion needs to find where the XMIPP software is installed, thus we have two option again:
1.  Making a link of the _build_ (recomended)
    ```
    ln -s ~/xmipp-bundle/build ~/scipion2/software/em/xmipp
    ```
    **Notice that the link destination directory has to coincide to the XMIPP_HOME variable in `~/.config/scipion/scipion.conf`**

or

2.  Editing the `~/.config/scipion/scipion.conf` to point to the Xmipp build
    ```
    $ gedit ~/.config/scipion/scipion.conf
    (update the line)  >>>  XMIPP_HOME = ~/xmipp-bundle/build
    ```
***

After that, Scipion should normally launch. We can check it by
```
cd ~/scipion2
./scipion
```
Some test can be run to check that all work fine. For instance,
```
./scipion test xmipp3.tests.test_protocols_xmipp_mics.TestXmippExtractParticles
```