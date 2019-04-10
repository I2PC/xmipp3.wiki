Let's assume that we want to make a new Xmipp version from the 'devel' branch with a version name **X.YY.ZZ** where **X=3** (to keep the main version number to be able to sort the version as usual. Also to keep the name *xmipp3*), **YY=Year** of the release, **ZZ=Month** of release. Also, we name the version following the [*** series](https://doodle.com/poll/3w47ufd9b9wpuaby?utm_campaign=poll_added_participant_admin&utm_medium=email&utm_source=poll_transactional&utm_content=gotopoll-cta#table)... 

### Make a testing branch
Create a branch where freeze the code and fix some minor bug before to upgrade the version. The usual name for that branch is 'release-X.YY.ZZ'.

### Set the version to the code
There are three types of version tags. One is the plugin version (in sync with pypi), other is the software version (related with the name of the tgz hosted in the Scipion web) and, finally, the third is the linking from the plugin to the software.

 * **Pypi version**: It must be set at `$XMIPP_BUNDLE/src/scipion-em-xmipp/setup.py` --> [setup( ... version=YY.ZZ ...)](https://github.com/I2PC/scipion-em-xmipp/blob/c12a1115f268ec77edd34bf5c84e6ffad256a818/setup.py#L43). This must be sync with [the pypi versions](https://pypi.org/project/scipion-em-xmipp/#history) since this version is used when the pypi module is created and uploaded.
 * **Software version**: It must be set at `$XMIPP_BUNDLE/src/xmipp/xmipp` --> [XMIPP_VERSION=X.YY.ZZ](https://github.com/I2PC/xmipp/blob/f152af31ff8ab6400b77c7fb513aa3319901b3a3/xmipp#L41). This version is used when the software is compiled and the `xmipp_version` is done, to create the end-of-installation token (`$XMIPP_HOME/vX.YY.ZZ`) and when the bundle is created using `./xmipp tar ...` with an automatic version.
 * **Linking version**:It must be set at `$XMIPP_BUNDLE/src/scipion-em-xmipp/xmipp3/__init__.py` --> [_currentVersion = 'X.YY.ZZ'](https://github.com/I2PC/scipion-em-xmipp/blob/c12a1115f268ec77edd34bf5c84e6ffad256a818/xmipp3/__init__.py#L41). This is used to find the binaries to install.

### Create the bundles



### Update the plugin to the pypi repository