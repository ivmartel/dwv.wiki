This page lists the possible error thrown by the application with some explanation and a possible quick fix.

## Not a valid DICOM file 

Message: `Not a valid DICOM file (no magic DICM word found)`

All DICOM files should start with the DICOM prefix `DICM` (see [DICOM File Meta Information](https://www.dabsoft.ch/dicom/10/7.1/)). If not, it is not a valid DICOM. 

To fix the data you can use tolerant conversion tools such as [gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page). Convert the data to raw with `gdcmconv --raw -i {in-dcm_file_path} -o {out-dcm_file_path}`.

## RequestError

Message: `RequestError: An error occurred while retrieving the file: (http) 0.`

The data cannot be accessed, either because it does not exist, there had been a problem while transmitting it or because you do not have access permission to it. One possible reason for permission denial can be related to [Same origin policy](http://en.wikipedia.org/wiki/Same-origin_policy). It forbids pages on different domains to access each others' data. For development purposes, browsers do have a switch to allow this:
 * Google Chrome: launch with `--disable-web-security` argument (see the [list](http://peter.sh/experiments/chromium-command-line-switches)),
 * Safari: same switch as Google Chrome `--disable-web-security`,
 * Firefox: in `about:config` set `security.fileuri.strict_origin_policy` to false (see [fileuri.strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy)).

See [getting-around-same-origin-policy](http://romkey.com/2011/04/23/getting-around-same-origin-policy-in-web-browsers/) for more details.

If you are accessing local files from the dwv url, you need to allow the browser to do it. 
 * Google Chrome: same as above or launch with '--allow-file-access' argument
 * Firefox: see [links to local pages](http://kb.mozillazine.org/Links_to_local_pages_do_not_work#Firefox_1.5.2C_SeaMonkey_1.0_and_newer)