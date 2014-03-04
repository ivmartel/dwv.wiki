This page lists the possible error thrown by the application with some explanation and a possible quick fix.

## Not a valid DICOM file 

Message: `Not a valid DICOM file (no magic DICM word found)`

All DICOM files should start with the DICOM prefix `DICM` (see [DICOM File Meta Information](https://www.dabsoft.ch/dicom/10/7.1/)). If not, it is not a valid DICOM. 

To fix the data you can use tolerant conversion tools such as [gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page). Convert the data to raw with `gdcmconv --raw -i {in-dcm_file_path} -o {out-dcm_file_path}`.

## RequestError

Message: `RequestError: An error occurred while retrieving the file: (http) 0.`

One possible reason can be related to [Same origin policy](http://en.wikipedia.org/wiki/Same-origin_policy). It forbids pages on different domains to access each others' data. For development purposes, browsers do have a switch to allow this:
 * Google chrome: launch with `--disable-web-security` argument (see the [list](http://peter.sh/experiments/chromium-command-line-switches)).
 * Firefox: in about:config set `security.fileuri.strict_origin_policy` to false (see [fileuri.strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy)).

