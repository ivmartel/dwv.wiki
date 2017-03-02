This page lists the possible error thrown by the application with some explanation and a possible quick fix.

## Not a valid DICOM file 

Message: `Not a valid DICOM file (no magic DICM word found)`

All DICOM files should start with the DICOM prefix `DICM` (see [DICOM File Meta Information](https://www.dabsoft.ch/dicom/10/7.1/)). If not, it is not a valid DICOM. 

To fix the data you can use tolerant conversion tools such as [gdcm](http://gdcm.sourceforge.net/wiki/index.php/Main_Page). Convert the data to raw with `gdcmconv --raw -i {in-dcm_file_path} -o {out-dcm_file_path}`.

## RequestError

Message: `RequestError: An error occurred while retrieving the file: (http) 0.`

The data cannot be accessed, either because it does not exist, there has been a problem while transmitting it or because you do not have access permission to it. 

The debug window of your browser should give you more info of the reason why the request did not succeed.

One possible reason for permission denial can be related to [Same origin policy](http://en.wikipedia.org/wiki/Same-origin_policy). It forbids pages on different domains to access each others' data. Check your browser log for: 'Cross-Origin Request Blocked' in Firefox or 'No Access-Control-Allow-Origin' in Chrome. DWV should be hosted on the same server as the data or you need to enable Cross-Origin Resource Sharing (CORS), see [enable-cors.org](http://enable-cors.org/) for details.

The same happens when accessing local file(s) from the dwv url. For development purposes, browsers do have a switch to allow this:
 * Google Chrome: launch with the `--disable-web-security` argument (see the [list](http://peter.sh/experiments/chromium-command-line-switches/#disable-web-security)),
 * Apple Safari: in Safari preferences, Advanced, tick 'Show Develop menu in menu bar'. Then in the develop menu, tick: 'Disable Local File Restrictions'.
 * Mozilla Firefox: in `about:config` set `security.fileuri.strict_origin_policy` to false (see [fileuri.strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy)).

For a more detailed procedure, see [How-to-run-things-locally](https://github.com/mrdoob/three.js/wiki/How-to-run-things-locally) on the three.js wiki.