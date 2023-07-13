Error message: `InvalidVersionSpec: Invalid version '5.11.3imageio>=2.5.0': invalid character(s)`

The package _pyvistaqt_ installed by an old version of the plugin _flexutils_ or _tomoviz_ in the enviroment _scipion3_ has a bug in the version _pyvistaqt_=0.3.0. To fix it and be able to install _DLTK_ run: 

`conda activate scipion3`

`pip uninstall pyvistaqt`

`pip install pyvistaqt==0.4.0`

If there is any plugin that require _pyvistaqt_ ([scipion-em-tomoviz](https://github.com/scipion-em/scipion-em-tomoviz)), please update it

