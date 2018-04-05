## Overview

Currently, all systems use proprietary file formats. These are generally viewable with vendor specific software. In most cases a MATLAB interface is provided that enables "software independend" access to the saved data. Depending on the use case of the user, currently the vendor specific software and the MATLAB interfaces are used in parallel. 

## Currently used systems

* iThera Medical, MSOT / RSOM
  * Proprietary .nod file format
  * Scan data .xml file with meta data
  * MATLAB interface to access saved data as matrices 
  * Python Toolbox to access .nod files

* Seno Medical 
  * Proprietary .lom file format
  * 3D+t file format with interleaved PA and US images
  * MATLAB interface to work with LOM files

* Visualsonics
  * Proprietary file format
  * some metadata contained in the header of the data file
  * most meta data is contained in a separate xml file
  * Multi-Modal PA-US images are stored in two separate binary files
  * MATLAB conversion tool to convert into .mat files

* PreXion
  * ?

* Fraunhofer DiPhas (DKFZ system)
  * Proprietary NRRD file format
  * meta data integrated into header of data file
  * additional meta data available as .xml
  * NRRD file format integratable into Python, MATLAB and c++ with open tools/packages