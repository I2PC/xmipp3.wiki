## New directory structure
With the pull request [169](https://github.com/I2PC/xmipp/pull/169), we have changed the directory structure of the Xmipp repository.

### Why?
We want to simplify the installation and allow external tools to analyze our code.

It will also allow you to use `git` directly from the root directory.


### What has changed?
We moved majority of the repository files from the root directory to the _src/xmipp_ directory.
Commit [543c48a](https://github.com/I2PC/xmipp/tree/543c48a726c827bae1a2366323ef980a172a7b67) shows the repository with the original layout:  
<pre>
.  
├── applications/  
├── bindings/  
├── CHANGELOG.md  
├── external/    
├── install/   
├── libraries/  
├── LICENSE  
├── README.md  
├── resources/  
├── SConscript  
├── SConstruct  
├── scripts/  
├── sonar-project.properties  
├── tar.py  
├── tests/  
└── xmipp  
</pre>
**Layout after the change:**
<pre>
.  
├── CHANGELOG.md  
├── LICENSE  
├── README.md  
├── scripts/  
├── sonar-project.properties  
├── src/  
│   └── xmipp/
│       ├── applications/  
│       ├── ...   
│       └── tests/  
└── xmipp
</pre>

### What does it mean for me as a user?
We recommend you to remove the current installation and replace it with a new version:
* In Scipion: Nothing to do. Just update the plugin version and the binaries when available.
* In Standalone: remove entire Xmipp folder, clone the repository again and run `xmipp` script in the root


### What does it mean for me as a developer?
To avoid possible issues, we recommend you to move entire Xmipp folder to a backup directory, clone the repository again and run `xmipp` script in the root.
```
cd
mv xmipp-bundle xmipp-bundle-BCKP
git clone https://github.com/I2PC/xmipp xmipp-bundle
```

In case you have an existing branch (with old directory structure), you might experience merge conflict while creating a PR to the new directory structure. 

We recommend you to create a patch, manually alter the paths to the files (with accordance to the new repository layout), and apply the patch in the new repository, as described [here](https://stackoverflow.com/a/3493881/5484355) 

Make sure that any deleted / newly created file is in the proper location. 

If none of this works, please contact us at `i2pc@cnb.csic.es`
