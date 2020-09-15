# Introduction

XMIPP software is split in three repositories (XmippCore, XmippViz and Xmipp) plus the plugin repository (scipion-em-xmipp). All this four repositories are in [I2PC gitHub](https://github.com/i2pc).

*  **scipion-em-xmipp**: It is the plugin. The protocol (wrapper), the viewer, the test...
*  **xmipp**: EM-reconstraction methods. Usually wrote in C++.
*  **xmippCore**: Low-level image-processing and EM-images definitions. Here there are the metadata_label.h/.cpp,  metadata.h/.cpp and data.h/.cpp...
*  **xmippViz**: Basically ShowJ and Picker viewer. Java code.


*TODO: Put here tree diagrams and explanation of the whole xmipp-bundle*