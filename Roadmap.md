See the [issues](https://github.com/ivmartel/dwv/issues) for short term road map.
Other ideas:

* Improve [[Dicom Support]]
* Follow [BIR](http://wiki.ihe.net/index.php?title=Basic_Image_Review) requirements
* [MPR](http://en.wikipedia.org/wiki/X-ray_computed_tomography#Multiplanar_reconstruction)
* Better quantification with object properties window
* WebGL:
 * for example for projections as kyle, for 3D rendering...
 * Still no support on ios: [caniuse:webgl](http://caniuse.com/webgl), maybe [soon](http://blog.playcanvas.com/apple-embraces-webgl/)
 * WebGL on Chrome for Android is sometimes not activated due to hardware restrictions, go to about://flags and disable ignore-gpu-blacklist (first one), also see chrome://gpu for diagnostic
* Use [OpenLayers](http://en.wikipedia.org/wiki/OpenLayers) (as 3dicom)?
* Validate html
* Use [dat-gui](https://github.com/dataarts/dat.gui)?
* Other gestures? w3c [demos](http://www.w3.org/community/ar/demos-and-projects/) (see [therapixel](http://www.therapixel.com/) or [tedcas](http://www.tedcas.com/))
* register on stores:
 * [Firefox](https://marketplace.firefox.com/): see [quick start](https://marketplace.firefox.com/developers/docs/quick_start), [Mozilla Demo](https://developer.mozilla.org/en-US/demos/)
 * [Google Play](https://play.google.com/store): see [publish](https://developers.google.com/chrome/web-store/docs/publish)
 * [Google Chrome](https://chrome.google.com/webstore): [web apps on mobile](https://github.com/MobileChromeApps/mobile-chrome-apps/blob/master/README.md), [drive app](https://developers.google.com/drive/v3/web/listing)
 * [Windows Apps](http://www.windowsphone.com/en-us/store/featured-apps)
 * [Amazon Apps](http://amazon.com/mobileapps)
* cloud pickers: [google](https://developers.google.com/picker/docs/), [dropbox](https://www.dropbox.com/developers/chooser#javascript), Microsoft [onedrive](https://dev.onedrive.com/sdk/js-v6/js-picker-open.htm)
* cloud apps: [cozy](https://cozy.io), [owncloud](https://owncloud.org/)

(app info on [AppCircus](http://appcircus.com) or [AppsFuel](http://blog.appsfuel.com/))

## Open source medical

 * Distribution related: [debian-med](http://www.debian.org/devel/debian-med/) ([imaging](https://wiki.debian.org/DebianMedImaging) and [imaging packages](http://debian-med.alioth.debian.org/tasks/imaging)), [fedora-med](http://fedoraproject.org/wiki/SIGs/FedoraMedical) ([imaging](http://fedoraproject.org/wiki/Medical_Imaging)), [ubuntu-med](http://ubuntuguide.org/wiki/Ubuntu-Med_FAQ), [opensuse-med](http://en.opensuse.org/Portal:Medical) (last update 2010)
 * Hospital Information systems / Patient record:
   * [gnumed](http://wiki.gnumed.de/bin/view/Gnumed): open patient record
   * [gnu health](http://health.gnu.org/): free health and hospital information system. Uses viewers like [Ginkgo](http://ginkgo-cadx.com) or [Aeskulap](http://aeskulap.nongnu.org/) ([ref](http://opensource.com/health/13/3/interview-luis-falcon-gnu-health))
   * [OpenMRS](http://openmrs.org/): has a [radiology module](https://wiki.openmrs.org/display/docs/Radiology+Module+with+dcm4chee) using dcm4chee + weasis/ovyiam. Looking at [Open Web Apps](https://wiki.openmrs.org/display/projects/Add+Support+for+Open+Web+Apps) integration...
 * Lists: [medfloss](http://www.medfloss.org), [wikipedia](http://en.wikipedia.org/wiki/List_of_open-source_healthcare_software), [openhub](https://www.openhub.net/) ([dwv](https://www.openhub.net/p/dwv))
 * [Cenatic](http://www.cenatic.es/) (for Spain, not only medical)

Some refs:
 * [The Evolving Role of Open Source Software in Medicine and Health Services](http://timreview.ca/article/648), a bit long... (01/2013)
 * [Lawyer demands software source](http://www.zdnet.com/cyborg-lawyer-demands-software-source-1339330089/) (01/2012)
 * [Open Source Software: A Primer for Health Care Leaders](http://www.chcf.org/publications/2006/03/open-source-software-a-primer-for-health-care-leaders) (US, 2006)
 * About licenses: [License_compatibility](https://en.wikipedia.org/wiki/License_compatibility) (on wikipedia)


## Funding

* [Challenges](http://www.health2con.com/devchallenge/) from health2con (US) (as done in this [presentation](http://www.slideshare.net/cthan/ocular-imaging-challenge))
* [MozillaIgnite](https://mozillaignite.org/) (US) (see [terms](https://mozillaignite.org/terms_development/))
* [Firefox OS](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox_OS): ~~[phones-for-apps](https://hacks.mozilla.org/2013/05/phones-for-apps-for-firefox-os/)~~
* [Heritage Challenge](https://heritagechallenge.openmhealth.org/heritage/) with [Open mHealth](http://openmhealth.org)
* [Wayra](http://www.wayra.org) (Spain)
* NGO
 * Society for Imaging Informatics in Medicine: [SIIM](http://www.siimweb.org/)
 * International Medical Informatics Association: [IMIA](http://www.imia-medinfo.org)
 * European Federation for Medical Informatics: [EFMI](http://www.efmi.org/)
 * Association française d'informatique médicale: [AIM](http://france-aim.org/)
* Raising platforms: [Kickstarter](http://www.kickstarter.com/), [Indiegogo](http://www.indiegogo.com/), [Fundly](http://fundly.com/), [Crowdfunder](http://www.crowdfunder.com/)