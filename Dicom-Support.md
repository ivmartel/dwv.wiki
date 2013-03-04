This page details which parts of DICOM the DWV supports and also plans to support...

## Transfer syntaxes
See a full [list](http://docs.intersystems.com/ens20102/csp/docbook/DocBook.UI.Page.cls?KEY=EDICOM_transfer_syntax) on intersystems.

 * 1.2.840.10008.1.2: Implicit VR - Little Endian -> OK
 * 1.2.840.10008.1.2.1: Explicit VR - Little Endian -> OK
 * 1.2.840.10008.1.2.1.99: Deflated Explicit VR - Little Endian -> <font color="red">NO</font> (low priority)
 * 1.2.840.10008.1.2.2: Explicit VR - Big Endian -> OK
 * 1.2.840.10008.1.2.4.100: MPEG2 Image Compression -> <font color="red">NO</font> (low priority)
 * 1.2.840.10008.1.2.4.5\*, 6\*, 7\* and 8\*: JPEG -> <font color="red">NO</font>. Tried using [jpg.js](https://github.com/notmasteryet/jpgjs) but it does not recognise JFIF marker FFC1 and FFC3 (see [jpeg](http://www.impulseadventure.com/photo/jpeg-decoder.html) details) which seem to be used in the test data (compsamples_jpeg*) from the [nema](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG04/)...
 * 1.2.840.10008.1.2.4.9*: JPEG 2000 -> <font color="red">NO</font>. Tried using [j2k.js](https://github.com/kripken/j2k.js) but I'm having troubles plotting the result data (2 channels?).
 * 1.2.840.10008.1.2.5 RLE -> <font color="red">NO</font> (low priority)

## Data elements
See structure [explanations](http://www.medinfo.cdac.in/repo/docs/tut/DCM%20v2.1/HomePage.html#dataelement). Need to check the support of all possible Value Representations (VR)...

## Test data

 * NEMA [WG04](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG04): ftp access to different kind of DICOM data with jpeg, jpegls, jpeg2000...
 * [osirix](http://pubimage.hcuge.ch:8080/): a lot of example data sets (all encoded in JPEG2000 transfer syntax),
 * [gdcmData](http://sourceforge.net/apps/mediawiki/gdcm/index.php?title=General_questions#What_is_gdcmData_.3F): repository for their regression dashboard,
 * [nanodicom](https://github.com/nanodocumet/Nanodicom): see the 'samples' folder of this php DICOM toolkit,
 * [fruits](http://insideinsides.blogspot.com): Magnetic Resonance Imaging of Foods, retrieved some data some time ago, not sure it is still available
 * Demo data for XTK: http://x.babymri.org/?53320924&.dcm (no need to disable web security??)
 * Wado demo data from Switzerland (JPEG2000): [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/wado?requestType=WADO&contentType=application/dicom&studyUID=2.16.840.1.113669.632.20.1211.10000744858&seriesUID=1.3.6.1.4.1.19291.2.1.2.2413568109772100001&objectUID=1.3.6.1.4.1.19291.2.1.3.2413568110716100007)
 * See the list of [aycan](http://www.aycan.de/lp/sample-dicom-images.html)

## PACS
 * [Conquest](http://ingenium.home.xs4all.nl/dicom.html): [1.4.16](ftp://ftp-rt.nki.nl/outbox/MarcelVanHerk/dicomserver/dicomserver1416.zip) with update [k](ftp://ftp-rt.nki.nl/outbox/MarcelVanHerk/dicomserver/ConquestUpdate1416k.zip) (otherwise no wado with application/dicom)
    * Under Fedora 18: [install under ubuntu linux](http://blog.kyodium.net/2010/10/install-conquest-on-ubuntu-1004.html) after [installing apache](http://www.howtoforge.com/installing-apache2-with-php5-and-mysql-support-on-fedora-17-lamp)
      * the g++ fedora package is called `gcc-c++`
      * the cgi-bin folder is in `/var/www` 
      * launching services is done using `systemctl`: for example `systemctl start httpd.service` and `systemctl start mysqld.service`
    * Under Windows7: 
      * using [wamp5](http://www.wampserver.com/) (install as admin, see [forum](http://forum.wampserver.com/read.php?1,88043)), the cgi bin folder is in `wamp/bin/apache/apache##/cgi-bin`
      * Mysql provides a bundle including a server: [MySQL Community Server](http://www.mysql.com/downloads/mysql/)
 * [dcm4che](http://www.dcm4che.org/):
  * [2.17.1 Installation](http://www.dcm4che.org/confluence/display/ee2/Installation)

Note: for development purposes, run Google Chrome with `--disable-web-security` if DWV is not deployed with your PACS.

## Test PACS

 * List: http://www.dcm4che.org/confluence/pages/viewpage.action?pageId=393
 * https://cardiacatlas.org:8443/dcm4chee-web/ (see http://www.cardiacatlas.org/web/guest/data-access for access)
 * Gimias: http://gimias.org/home/news/170-it-services-of-gimias-development-team
 * [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/dcm4chee-web3/), user/user

## Links
 
 * DICOM is easy: [[http://dicomiseasy.blogspot.com.es/]]
 * David Clunie: [[http://www.dclunie.com/medical-image-faq/html/]]
 * Lookup: [[http://dicomlookup.com]] and [[http://www.dicomtags.com]]
 * GDCM: [[http://www.creatis.insa-lyon.fr/software/public/Gdcm/ConformanceSummary.html]] and [presentation](http://2011.rmll.info/IMG/pdf/gdcm.pdf)