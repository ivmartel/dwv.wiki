Error: Not a valid DICOM file (no magic DICM word found).

Quick fix for above error.
1. Install[gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page)
1.  Use -raw option of gdcmconv like this
   gdcmconv --raw -i {dcm_file_path} -o {dcm_file_path}