Error: Not a valid DICOM file (no magic DICM word found).

Quick fix for above error.

1. Install [gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page)

2. Use -raw option with gdcmconv  like this - gdcmconv --raw -i {dcm_file_path} -o {dcm_file_path}


***
_Hi, I'm not sure I get what message you want to pass with this page. How to fix data that does not load in dwv? If the data is valid DICOM, I would prefer to fix dwv..._