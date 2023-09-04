This is a list of long term ideas (in addition to short term [issues](https://github.com/ivmartel/dwv/issues)):

* Improve [Dicom Support](https://ivmartel.github.io/dwv/doc/stable/tutorial-conformance.html): RT STRUCT [#306](https://github.com/ivmartel/dwv/issues/306), DICOM Seg [#932](https://github.com/ivmartel/dwv/issues/932), overlays [#585](https://github.com/ivmartel/dwv/issues/585), waveforms?
* Switch to es6 [#399](https://github.com/ivmartel/dwv/issues/399)
* more cloud integrations: Microsoft Azure ([dicom-services-overview](https://docs.microsoft.com/en-us/azure/healthcare-apis/dicom/dicom-services-overview)), Google cloud ([dicom](https://cloud.google.com/healthcare-api/docs/concepts/dicom)), [cozy](https://cozy.io), [owncloud](https://owncloud.org/), Microsoft [onedrive](https://onedrive.com) ([picker](https://dev.onedrive.com/sdk/js-v6/js-picker-open.htm))
* Add DICOM series filter [#646](https://github.com/ivmartel/dwv/issues/646)
* Improve parsing and display speed...
* Better quantification / labelling tools
* 3D segmentation tools
* Support high resolution data: [OpenLayers](http://en.wikipedia.org/wiki/OpenLayers) (as 3dicom)?
* 3D rendering: WebGL ([caniuse:webgl](http://caniuse.com/webgl))?
* Follow [BIR](http://wiki.ihe.net/index.php?title=Basic_Image_Review) requirements

(app info on [AppCircus](http://appcircus.com) or [AppsFuel](http://blog.appsfuel.com/))

## Open source medical

 * Distribution related: [debian-med](http://www.debian.org/devel/debian-med/) ([imaging](https://wiki.debian.org/DebianMedImaging) and [imaging packages](http://debian-med.alioth.debian.org/tasks/imaging)), [fedora-med](http://fedoraproject.org/wiki/SIGs/FedoraMedical) ([imaging](http://fedoraproject.org/wiki/Medical_Imaging)), [ubuntu-med](http://ubuntuguide.org/wiki/Ubuntu-Med_FAQ), [opensuse-med](http://en.opensuse.org/Portal:Medical) (last update 2010)
 * Hospital Information systems / Patient record:
   * [OpenEMR](https://www.open-emr.org/): open source electronic health records and medical practice management solution
   * [GNUmed](https://www.gnumed.de/documentation/): open patient record
   * [GNU Health](http://health.gnu.org/): free health and hospital information system. Uses viewers like [Ginkgo](http://ginkgo-cadx.com) or [Aeskulap](http://aeskulap.nongnu.org/) ([ref](http://opensource.com/health/13/3/interview-luis-falcon-gnu-health))
   * [OpenMRS](http://openmrs.org/): has a [radiology module](https://wiki.openmrs.org/display/docs/Radiology+Module+with+dcm4chee) using dcm4chee + weasis/ovyiam. Looking at [Open Web Apps](https://wiki.openmrs.org/display/projects/Add+Support+for+Open+Web+Apps) integration...
   * [LibreHealth](http://librehealth.io/): code on [gitlab](https://gitlab.com/librehealth)
   * [HospitalRun](http://hospitalrun.io/): code on [github](https://github.com/HospitalRun/hospitalrun-frontend)
 * Lists: [medfloss](http://www.medfloss.org), [wikipedia](http://en.wikipedia.org/wiki/List_of_open-source_healthcare_software), [openhub](https://www.openhub.net/) ([dwv](https://www.openhub.net/p/dwv))
 * [Cenatic](http://www.cenatic.es/) (for Spain, not only medical)

Some refs:
 * [Open innovation will be the winning strategy for digital sovereignty and human progress in the new decade ](https://github.blog/2021-03-22-open-innovation-winning-strategy-digital-sovereignty-human-progress/), with a ref to dwv!! (04/2021)
 * [The Evolving Role of Open Source Software in Medicine and Health Services](http://timreview.ca/article/648), a bit long... (01/2013)
 * [Lawyer demands software source](http://www.zdnet.com/cyborg-lawyer-demands-software-source-1339330089/) (01/2012)
 * [Open Source Software: A Primer for Health Care Leaders](http://www.chcf.org/publications/2006/03/open-source-software-a-primer-for-health-care-leaders) (US, 2006)
 * About licenses: [License_compatibility](https://en.wikipedia.org/wiki/License_compatibility) (on wikipedia)


## Funding

* [Challenges](http://www.health2con.com/devchallenge/) from health2con (US) (as done in this [presentation](http://www.slideshare.net/cthan/ocular-imaging-challenge))
* [Wayra](https://www.wayra.com/) (Spain)
* NGO
 * Society for Imaging Informatics in Medicine: [SIIM](https://siim.org/)
 * International Medical Informatics Association: [IMIA](https://imia-medinfo.org)
 * European Federation for Medical Informatics: [EFMI](https://efmi.org/)
 * Association française d'informatique médicale: [AIM](https://www.france-aim.org)
* Raising platforms: [Kickstarter](http://www.kickstarter.com/), [Indiegogo](http://www.indiegogo.com/), [Fundly](http://fundly.com/), [Crowdfunder](http://www.crowdfunder.com/)


## Epics


Following are requirements relevant to the usage of DICOM data produced by an image acquisition machine.

### Patient access/share DICOM
> As a patient, I want to have access to my DICOM files and share them.

Examples:
 * patient shares DICOM with doctor for (second) opinion
 * patient shares DICOM anonymously with hospital/group/company for clinical trial, AI training...

### Doctor access/share DICOM
> As a doctor, I want to have access to a patient DICOM files (with his agreement), have the possibility to annotate them and optionally share them.

Examples:
 * doctor views and annotates DICOM to give opinion
 * doctor shares DICOM with other doctor for (second) opinion
 * doctor shares DICOM anonymously with hospital/group/company for image analysis
 * doctor shares annotated DICOM anonymously with hospital/group/company for clinical trial, AI training...
 * doctor shares (annotated) DICOM anonymously with public for educational purposes (web, blog, special app...)

### Solution
The DICOM data could be uploaded to a private cloud storage with the patient owning it. The storage could be a generic one (for example Google Drive) or a specific medical one (for example a hospital HIS with external access). A storage system that wants to meet the previous requirements would need to implement the following:
 * a DICOM Web Viewer to view data
 * a DICOM Web Annotator to add annotations to data
 * a DICOM Web Anonymiser to view/download anonymous data

Each functionality being accessible via access rights such as view, annotate and download decided at the moment of sharing the data. View and annotate could be done live between multiple users. Download can only be done anonymously to avoid a data breach.