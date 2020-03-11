## v0.27.0
This release brings big changes for the patient ones who waited all this time. Most of the GUI related code is gone (the one of the gui folder), you will now find it in the jquery demo clients. This meant for a more consistent load event handling, see the doc for more and also the new `urlsLoader` test. 

:warning: Careful when updating, the API of the app class has changed quite a bit! It provides less handlers and more setters, also see the doc for more. The doc template changed too, I hope it makes it clearer, check it out [here](https://ivmartel.github.io/dwv/demo/stable/doc/).

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.27.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.27.0) |
:star: [958](https://en.wikipedia.org/wiki/958)

*Posted on March 11th, 2020*

## v0.26.0
This release brings RLE decoding, support for files with no DCIM preamble and some minor fixes.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.26.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.26.0) |
:star: [819](https://en.wikipedia.org/wiki/819)

*Posted on May 12th, 2019*

## v0.25.2
First patch for v0.25 for a more generic layer container size calculation.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.25.2) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.25.2) |
:star: [710](https://en.wikipedia.org/wiki/710)

*Posted on October 8nd, 2018*

## v0.25.1
First patch for v0.25 for a better layer container size calculation.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.25.1) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.25.1) |
:star: [706](https://en.wikipedia.org/wiki/706)

*Posted on October 4nd, 2018*

## v0.25.0
This a quick and small release that changes the sizing behaviour, no more `fitToWindow` option, the viewer will fit its size to the container div (issue [#579](https://github.com/ivmartel/dwv/issues/579)).

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.25.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.25.0) |
:star: [704](https://en.wikipedia.org/wiki/704)

*Posted on October 2nd, 2018*

## v0.24.1
This patch brings more robust window width and a small twist to DICOMDIR.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.24.1) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.24.1) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [699](https://en.wikipedia.org/wiki/699)

*Posted on September 25th, 2018*

## v0.24.0
This release brings a first implementation of DICOMDIR support (not fully standard), some improvements and some bug fixes. Thanks to contributors!

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.24.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.24.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [682](https://en.wikipedia.org/wiki/682)

*Posted on August 24th, 2018*

## v0.23.6
Sixth patch to fix some drawing related issues.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.6) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.6) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [640](https://en.wikipedia.org/wiki/640)

*Posted on June 13th, 2018*

## v0.23.5
Fifth patch to add access to the DICOM tags from the app (needed for some examples).

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.5) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.5) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [635](https://en.wikipedia.org/wiki/635)

*Posted on June 7th, 2018*

## v0.23.4
Fourth patch to fix module exports for Konva.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.4) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.4) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [610](https://en.wikipedia.org/wiki/610)

*Posted on April 18th, 2018*

## DICOM viewer survey publication

I just came by this 2015 free publication where DWV is mentioned: [A Survey of DICOM Viewer Software to Integrate Clinical Research and Medical Imaging](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4788610/). 

*Posted on April 5th, 2018*

## OpenEMR integration

DWV has been integrated in [OpenEMR](https://en.wikipedia.org/wiki/OpenEMR), an open source Electronic Medical Records (EMR) management software. 

See the 📰 release: [OpenEMR Releases Medical Image Viewing Support](http://www.openhealthnews.com/content/openemr-releases-medical-image-viewing-support) or this post on the OpenEMR blog: [OpenEMR Medical Image Viewer](https://www.open-emr.org/blog/post/medical-image-viewer/).

This is an initial basic integration of dwv 0.21, more to come! Here it is in their repo: [assets/dwv-0-21-0](https://github.com/openemr/openemr/tree/master/public/assets/dwv-0-21-0) and [library/js/dwv](https://github.com/openemr/openemr/tree/master/library/js/dwv).

*Posted on March 29th, 2018*

## v0.23.3
Third patch to fix node integration.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.3) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.3) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [600](https://en.wikipedia.org/wiki/600)

*Posted on March 25th, 2018*

## v0.23.2
Second patch to fix event handlers in frameworks.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.2) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.2) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [595](https://en.wikipedia.org/wiki/595)

*Posted on March 19th, 2018*

## v0.23.1
First patch to fix AMD modules.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.1) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.1) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [590](https://en.wikipedia.org/wiki/590)

*Posted on March 18th, 2018*

## v0.23.0
The release improves performance: instead of creating one canvas per slice/frame for the drawing, it just creates one. This was spotted by @rafasoyyo who also helped developing the solution, thanks!

This release also brings a big file/folder reorganisation to allow to use service workers. Since they need to be at the root of the folder they serve, viewers needed to adapt their structure. They now have independent repositories: dwv-simplistic, dwv-jqui and dwv-jqmobile. While I was at it, I now better use npm and have moved most of the external dependencies out to get them via a npm install or yarn. This simplifies dependency handling and makes more sense with the bot monitoring them (greenkeeper).

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.23.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.23.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [585](https://en.wikipedia.org/wiki/585)

*Posted on March 11th, 2018*

## v0.22.1
This patch 🎅 release fixes a few issues such as the MONOCHROME1 representation display and some annotations glitches. Happy holidays!

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.22.1) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.22.1) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [540](https://en.wikipedia.org/wiki/540)

*Posted on December 19th, 2017*

## v0.22.0
This release brings a more powerful DICOM writer with more tests and allowed for some fixes in the DICOM parsing. It also brings many improvements such as the possibility to load all the DICOM files of a folder.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.22.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.22.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [530](https://en.wikipedia.org/wiki/530)

*Posted on November 30th, 2017*

## v0.21.0
This release gives decoders their own folder, JPEG lossless was updated and more events are sent for you to listen to. It also fixes the threshold filter behaviour.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.21.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.21.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [483](https://en.wikipedia.org/wiki/483)

*Posted on September 29th, 2017*

## v0.20.0
This release brings support for zipped DICOM files via a quite big re-factoring of the I/O classes. It also brings configurable overlays (via the overlay files in the locales folder), thanks @tmskmr for the initial pull request! The application is now also available in Spanish and Italian, thanks to the translation team! 

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.20.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.20.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [426](https://en.wikipedia.org/wiki/426)

*Posted on June 28th, 2017*

## v0.19.0
This release focuses on sorting out dependencies and making dwv module compatible. Dependencies have been updated (Konva and i18next). The release files are now included in the `dist` folder.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.19.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.19.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |

*Released on April 12th, Posted on June 28th, 2017*

## v0.18.0
This release brings a better slice sorting using the DICOM orientation matrix and allows loading data with a per slice  window/level. I would also like to welcome a new team member: the greenkeeper bot 🚀 ! He makes sure the dependencies always stay up to date. 

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.18.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.18.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/) |
:star: [371](https://en.wikipedia.org/wiki/371)

*Posted on March 27th, 2017*

## v0.17.0
This release improved the handling of annotations: their colour and legend can be edited from a summary table, new drawings were added: arrow and free hand, the line has been renamed to ruler. To support this, the version of the state file was bumped to v0.2.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.17.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.17.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

And also, a month ago, the repo reached its 300th :star:, thanks to all of you! Merry 🎄 !

*Posted on December 23th, 2016*

## v0.16.0
This quick release adds a small commit to ease the decoding web workers configuration. 

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.16.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.16.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on August 23th, 2016*

## v0.15.0
This release brings internationalisation. The interface can be in English, Russian, Chinese, French or German. If you want to contribute to the translations, see [dwv on Transifex](https://www.transifex.com/ivmartel/dwv/). The DICOM parsing has been improved and now support multi-frame data (but not encoded ones) and different character sets. A new tool has been added: Floodfill. 

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.15.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.15.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on July 21th, 2016*

## v0.14.0
This release introduces web workers for the DICOM data decoding. It also adds integration into cloud storage, for now Google Drive and Dropbox.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.14.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.14.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on March 9th, 2016*

## v0.13.0
This release allow for relative manifest files links which solves an issue with the dcm4chee integration. It also brings more events to attach to from your viewer.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.13.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.13.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

Coinciding with this release, today, the repo reached its 200th :star:, thanks to all of you!

*Posted on November 20th, 2015*

## Evolution of dwv visualised
DWV is so old it has history! See [Evolution of dwv](https://www.youtube.com/watch?v=sEVukiBr0EI) by Landon Wilkins on youtube.

*Posted on November 10th, 2015*

## Wordpress plugin
Just published the [DICOM Support](https://wordpress.org/plugins/dicom-support/) wordpress plugin! It allows to write a blog post and attach DICOM data and a viewer to it. See examples in the [dwvblog](http://dwvblog.co.nf/).

*Posted on October 22th, 2015*

## v0.12.0
This release brings big changes to the web page structure. HTML element finding has been centralised and defaults to classes in a main div instead of id. The jquery core dependency has been removed.

:checkered_flag: [milestone](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.12.0) |
:package: [release](https://github.com/ivmartel/dwv/releases/tag/v0.12.0) |
:blue_book: [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on October 20th, 2015*

## Evaluation of DICOM viewer software
This 'Evaluation of DICOM viewer software for workflow integration in clinical trials' [conference paper](http://proceedings.spiedigitallibrary.org/proceeding.aspx?articleid=2209781) makes an extensive comparison of DICOM viewers, including DWV!

*Posted on October 15th, 2015*

## v0.11.1
This release is a patch to version 0.11.1 that prevents page scroll and gives a proper error for non supported multi-frame data.

 * View the issues of milestone [0.11.1](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.11.1)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.11.1). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on September 30th, 2015*

## v0.11.0
This release brings support for the DICOM files containing JPEG encoded data thanks to open source jpeg decoder libraries, namely jpg.js from @notmasteryet and JPEGLosslessDecoderJS from the @rii-mango project.

The DICOM parser has been improved by using the DICOM dictionary only when needed. A wrapper class has been added to get the DICOM tags. It has been tested against dcmjs, a port of dcmtk via emscrypten, using the [dcmbench](https://github.com/ivmartel/dcmbench) project. At the same time the dictionary was update to the 2015 DICOM standard.

 * View the issues of milestone [0.11.0](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.11.0)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.11.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on September 18th, 2015*

## v0.10.1
This release is a patch to version 0.10.0 that removes (and speeds-up) an unnecessary swap in the dicomParser.

 * View the issues of milestone [0.10.1](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.10.1)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.10.1). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on June 26th, 2015*

## DICOM viewers review
DWV is among the 5 DICOM Viewers for any practice ([link](http://technologyadvice.com/medical/blog/5-dicom-viewers/)) that were reviewed by technologyadvice.com.

*Posted on June 1st, 2015*

## v0.10.0
Speeding up things! The parser gets a boost by avoiding some non needed copy of data and using a new JPEG2000 decoder. DICOM sequences get a better support. Adding optional event subscribing and simple state save as json.

 * View the issues of milestone [0.10.0](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.10.0)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.10.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on May 27th, 2015*

## Web Medical Image Atlas
Students from the Universidad Nacional Abierta y a Distancia of Bogotá published a paper about a [Open-Access Web-based Medical Image Atlas](http://www.sci.unal.edu.co/scielo.php?script=sci_arttext&pid=S1794-24702014000200003&lng=es&nrm=iso) using DWV.

*Posted on May 5th, 2015*

## v0.9.0
At last a simple API to set up the app! Allowed me to create a new test page in [tests/pacs/data](https://github.com/ivmartel/dwv/blob/master/tests/pacs/data/index.html) to check the DICOM loading. And also to create cool js fiddles, see the links on new [[API]] wiki page. The scroll tools has been promoted and a new protractor tool has been added. The release adds support for DICOM per slice rescale slope and intercept.

 * View the issues of milestone [0.9.0](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.9.0)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.9.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on March 3rd, 2015*

## VeNOS
VeNOS, a Vendor Neutral Open Source DICOM Solution for Cloud-based Medical Image Sharing based on DWV was presented at this RSNA: see the [abstract](http://archive.rsna.org/2014/14006020.html) and the AuntMinnie [interview](http://www.auntminnie.com/index.aspx?sec=road&sub=pac_2014&pag=dis&itemId=108972).

*Posted on November 30, 2014*

## v0.8.0
This release brings compatibility with the [Orthanc](http://www.orthanc-server.com) PACS via a dedicated plugin: [DwvExplorer](https://github.com/ivmartel/DwvExplorer). Beware if you are loading local files via a url, the scheme has changed, you need to use a special repeated key: `file` (see [User-Stories](https://github.com/ivmartel/dwv/wiki/User-Stories) and issue [111](https://github.com/ivmartel/dwv/issues/111)). This release also brings drag and drop support.

 * View the issues of milestone [0.8.0](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.8.0)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.8.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on November 24, 2014*

## v0.7.1
This version brings back drawing quantification (yet only measures) and allows for drawings per slice.

 * View the issues of milestone [0.7.1](https://github.com/ivmartel/dwv/issues?q=milestone%3A0.7.1+is%3Aclosed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.7.1). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on September 18, 2014*

## Integration with OpenClinica

[Tomas Skripcak](https://github.com/toskrip) made a speech at the [OpenClinica](https://www.openclinica.com/) 2014 Conference last June ([OC14](https://community.openclinica.com/conference/oc14program)) about his work on integrating OpenClinica with different IT systems. One of them is the Conquest PACS using DWV as a web viewer. You can find the presentation [here](https://community.openclinica.com/sites/fileuploads/akaza/cms-community/Tomas%20Skripcak%20-%20Lessons%20learned.pdf).

*Posted on July 22, 2014*

## v0.7.0
This version brings editable/undo-redoable/more stable shapes thanks to kineticjs. Connection to dcm4chee PACS is also now possible.

 * View the issues of milestone [0.7.0](https://github.com/ivmartel/dwv/issues?milestone=7&page=1&state=closed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.7.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on June 28, 2014*

## I Do Imaging
DWV now has its entry in [idoimaging](http://idoimaging.com)! See the program [entry](http://idoimaging.com/program/417) and the related blog [post](http://idoimaging.com/blog/?p=401). There is even a dcm4chee PACS [server](http://data.idoimaging.com:8080/dcm4chee-web3/) set up from which you can launch DWV (user: guest, pass: guest). 

*Posted on May 5th, 2014*

## v0.6.0
This version brings more flexible and configurable viewers. See for example the new simple viewer on the demo page. All feedback are welcome!
 * View the issues of milestone [0.6.0](https://github.com/ivmartel/dwv/issues?milestone=10&page=1&state=closed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.6.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on February 24, 2014*

## v0.5.1
First patch of the v0.5, this release uses the final jquery mobile version 1.4 and fixes hanging progress for the mobile version.
 * View the issues of milestone [0.5.1](https://github.com/ivmartel/dwv/issues?milestone=9&page=1&state=closed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.5.1). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on January 10, 2014*

## v0.5.0
This new release adds support for JPEG 2000 DICOM data, uses the HTML application cache for off-line usage, starts some app supports (chrome and firefox OS) and introduces user help.
 * View the issues of milestone [0.5.0](https://github.com/ivmartel/dwv/issues?milestone=6&page=1&state=closed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.5.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on December 18, 2013*

## v0.4.1
This one did not take long! There was a bug that made dwv not want to run with Internet Explorer (no support for a special array its' using). So for Internet Explorer I use the same code a for v0.3 which is a bit slower...
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.4.1). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on September 26, 2013*

## v0.4.0
And voila the fourth version! The main new functionality is the support for multi-slice data in multi-files or multi-urls. In terms of development, a lot has happen: continuous integration (see [travis](https://travis-ci.org/ivmartel/dwv)) with code linting, testing, minifying and documentation (see [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)). Github now provides binaries for releases so you can download the release zip file from the release page with everything to run dwv!
 
 * View the issues of milestone [0.4](https://github.com/ivmartel/dwv/issues?milestone=4&page=1&state=closed)
 * See the release [page](https://github.com/ivmartel/dwv/releases/tag/v0.4.0). 
 * Read the [doc](http://ivmartel.github.io/dwv/demo/stable/doc/)

*Posted on September 24, 2013*

## Conquest DICOM software 1.4.17 released
Featuring DWV as a possible image viewer! See the [announce](http://ingenium.home.xs4all.nl/dicom.html) and the [thread](http://forum.image-systems.biz/viewtopic.php?f=33&t=18892&sid=c5617ea354cb618a98f6d6561afa5c6c) on the forum.

*Posted on June 3, 2013*

## v0.3
Finally, here comes the third version of dwv. It contains its first PACS integration (see [[Pacs Support]]) and touch event support for the mobile interface. Thanks to [Marcel](https://github.com/marcelvanherk) for the Conquest PACS integration, to [Jose](https://github.com/jap1968) for his help with DICOM and all the others I bother to test dwv on different platforms.
 * View the issues of milestone [0.3](https://github.com/ivmartel/dwv/issues?milestone=3&page=1&state=closed)
 * Download the code from the [tags](https://github.com/ivmartel/dwv/tags) page. 
 * Browse the code from commit [b4e6dd9d](https://github.com/ivmartel/dwv/tree/b4e6dd9d27a5f594abaa8332a0f1c5712ef83f03).
 * See the [[Platform support]]

*Posted on May 8, 2013*

## v0.2
This is the second version of dwv. It was re-factored to allow multiple displays, specifically on desktop (using jquery-ui) and on mobile (using jquery-mobile). 
 * View the issues of milestone [0.2](https://github.com/ivmartel/dwv/issues?milestone=2&page=1&state=closed)
 * Download the code from the [tags](https://github.com/ivmartel/dwv/tags) page. 
 * Browse the code from commit [05f560b4](https://github.com/ivmartel/dwv/tree/05f560b455f4b57d640feb352ee6a2a173ce2ac3).

*Posted on November 6, 2012*

## DWV in use!
Anindita9 talks about dwv on her blog: [dicom-viewer-in-html-5](http://anindita9.wordpress.com/2012/05/18/build-medical-radiology-dicom-viewer-in-html-5-jquery-for-iphone/). Found while searching for [dwv dicom](https://www.google.com/search?q=dwv+dicom) on Google.

*Posted on May 18, 2012*

## v0.1
I created the first tag for dvw: v0.1. This is the first *kind of* working version. Download the code from the [tags](https://github.com/ivmartel/dwv/tags) page. Browse the code from commit [120ce945](https://github.com/ivmartel/dwv/tree/120ce945061d10178958fa58c468576ea5b16498).

*Posted on June 6, 2012*
