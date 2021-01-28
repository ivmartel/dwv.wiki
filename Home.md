<a href="https://github.com/ivmartel/dwv/wiki/images/dwv-v0.15.0-mobile.png"><img src="https://github.com/ivmartel/dwv/wiki/images/dwv-v0.15.0-mobile_small.png"/></a>

_Snapshot of dwv v0.15.0: 'mobile' in Chrome 52 under Windows 7._

DWV (DICOM Web Viewer) is an open source zero footprint medical image viewer. It uses only javascript and HTML5 technologies, meaning that it can be run on any platform that provides a modern browser (laptop, tablet, phone and even modern TVs). It can load local or remote data in DICOM format (the standard for medical imaging data such as MR, CT, Echo, Mammo, NM...) and provides standard tools for its manipulation such as contrast, zoom, drag, possibility to draw regions on top of the image and imaging filters such as threshold and sharpening. 

## Where do I start?

If you haven't already, try a [live demo](https://ivmartel.github.io/dwv/)! Or if you have data, try a [live instance](https://ivmartel.github.io/dwv-jqmobile/demo/stable/index.html), the open button allows you to open local/Google drive/Dropbox files or urls.

DWV is the core library for DICOM files parsing and manipulation. Example framework integration are available in separate repositories: [dwv-jqmobile](https://github.com/ivmartel/dwv-jqmobile), [dwv-jqui](https://github.com/ivmartel/dwv-jqui) and [dwv-simplistic](https://github.com/ivmartel/dwv-simplistic). Others such as [dwv-angular](https://github.com/ivmartel/dwv-angular), [dwv-react](https://github.com/ivmartel/dwv-react) and [dwv-vue](https://github.com/ivmartel/dwv-vue) are in development.

DWV is also available from:
 * Google [Drive web](http://drive.google.com/): right click on a DICOM file and choose `Open with`. DWV should appear in the `Suggested apps`, if not, choose `Connect more apps`, search for 'dwv' and connect it (see [managing drive apps](https://support.google.com/drive/answer/2523073) for details)
 * Google Chrome store: [dwv app](https://chrome.google.com/webstore/detail/dwv/elkmgopbfeoimigdmekflnapemieceja) (see the [chrome apps help](https://support.google.com/chrome/answer/3060053) for details)
 * WordPress: [dicom-support](https://wordpress.org/plugins/dicom-support/) plugin (see [demo](http://dwvblog.co.nf/))

## A note on the license
It is released under GNU GPL license (see the license.txt at the root of the source code). I choose GPL because it is for me a more sustainable open source license. If people are interested in this code, I prefer that they come to me and we discuss possible exchange (and possible other license such as BSD-like) rather than just take the code. Regarding GPL and Software as a Service (Saas) be aware of its limitations: see Tim O'Reilly's [post](http://radar.oreilly.com/2007/07/the-gpl-and-software-as-a-serv.html) and a more direct [answer](http://programmers.stackexchange.com/questions/220742/using-full-gpl-libraries-in-software-as-a-service-saas-models).

## User Documentation
* [[Blog]]: some sparse news
* [[Snapshots]]: snapshots of the application

## Development Documentation
* [[Roadmap]]: ideas for the future
* [[Benchmark]]: similar initiatives
* [[Javascript]]: javascript links

## Release Documentation
* [Dicom Support](https://ivmartel.github.io/dwv/doc/stable/tutorial-conformance.html): DICOM checklist
* [Pacs Support](https://ivmartel.github.io/dwv/doc/stable/tutorial-integrations.html): PACS checklist
* [User Stories](https://ivmartel.github.io/dwv/doc/stable/tutorial-user-stories.html): requirements of the application
* [Error Messages](https://ivmartel.github.io/dwv/doc/stable/tutorial-errors.html): possible errors of the application and how to overcome them
* [Module](https://ivmartel.github.io/dwv/doc/stable/tutorial-module.html): dwv as a module
* [Examples](https://ivmartel.github.io/dwv/doc/stable/tutorial-examples.html): running examples of dwv
* [Standards](https://ivmartel.github.io/dwv/doc/stable/tutorial-standards.html): standards I try to follow
* [Developing](https://ivmartel.github.io/dwv/doc/stable/tutorial-developing.html): the steps and tools recommended to develop dwv


