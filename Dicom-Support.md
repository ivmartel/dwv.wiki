This page details which parts of DICOM the DWV supports and also plans to support... This is mainly guided by the demo data that I have, so if you have data that is not supported, please provide me some and I'll try to integrate it.

## Transfer syntax
See a quick [list](http://docs.intersystems.com/ens20102/csp/docbook/DocBook.UI.Page.cls?KEY=EDICOM_transfer_syntax) or the [definition](http://www.dabsoft.ch/dicom/5/10/).

 * `1.2.840.10008.1.2`: Implicit VR - Little Endian -> <font color="green">v0.2</font>
 * `1.2.840.10008.1.2.1`: Explicit VR - Little Endian -> <font color="green">v0.2</font>
 * `1.2.840.10008.1.2.1.99`: Deflated Explicit VR - Little Endian -> <font color="red">NO</font>
 * `1.2.840.10008.1.2.2`: Explicit VR - Big Endian -> <font color="green">v0.2</font>
 * `1.2.840.10008.1.2.4.100`: MPEG2 Image Compression -> <font color="red">NO</font>
 * `1.2.840.10008.1.2.4.5\*, 6\*, 7\* and 8\*`: JPEG -> <font color="red">NO</font>. 
  * Tried using [jpg.js](https://github.com/notmasteryet/jpgjs) but it does not recognise JFIF marker FFC1 and FFC3 (see [jpeg](http://www.impulseadventure.com/photo/jpeg-decoder.html) details) which are used in jpeg Lossless data as in (compsamples_jpeg*) from the [nema](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG04/). See issue [#61](https://github.com/ivmartel/dwv/issues/61).
 * `1.2.840.10008.1.2.4.9*`: JPEG 2000 -> <font color="orange">v0.5beta</font> using 'openjpeg.js' from [j2k.js](https://github.com/kripken/j2k.js), see issue [#62](https://github.com/ivmartel/dwv/issues/62).
 * `1.2.840.10008.1.2.5`: RLE -> <font color="red">NO</font>

## Photometric Interpretation
See a quick [list](http://www.medicalconnections.co.uk/kb/Photometric_Interpretations) or the [definition](http://www.dabsoft.ch/dicom/3/C.7.6.3.1.2/). The [planar configuration](https://www.dabsoft.ch/dicom/3/C.7.6.3.1.3/) is used to define the memory layout of colour images.
 * `MONOCHROME1` -> <font color="green">v0.2</font>
 * `MONOCHROME2` -> <font color="green">v0.3</font>
 * `RGB` -> <font color="green">v0.3</font> (both planar configuration)
 * `YBR` -> <font color="red">NO</font>

## Data elements
All Value Representations (VR) should be supported. See a [quick list](http://www.dicomtags.com/vrs), the [definition](http://www.dabsoft.ch/dicom/5/6.2/) or an [example](http://www.leadtools.com/help/leadtools/v18/dicom/api/ltcommon/introdes.htm).

## WADO
Web Access to Dicom persistent Objects (WADO): [Part 18](http://medical.nema.org/Dicom/2011/11_18pu.pdf) of 2011. Data URL can be provided in the DWV URL using `?input=` since <font color="green">v0.3</font>.

Arguments follow regular URI standard.
 * `requestType`: WADO. **Required**
 * `contentType`: **Required**
  * application/dicom (see transfer syntax above for support)
  * image/jpeg <font color="green">v0.3</font>
  * image/gif <font color="green">v0.3</font>
  * image/png <font color="green">v0.3</font>
  * image/jp2 <font color="red">NO</font>
 * `studyUID`, `seriesUID`, `objectUID`. **Required**
 * `anonymise`: true or false.
 * If the type is image, then `rows`, `columns`, `windowWidth`, `windowCenter` and more can be specified.

Example: wado demo data from Switzerland (JPEG2000): [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/wado?requestType=WADO&contentType=application/dicom&studyUID=2.16.840.1.113669.632.20.1211.10000744858&seriesUID=1.3.6.1.4.1.19291.2.1.2.2413568109772100001&objectUID=1.3.6.1.4.1.19291.2.1.3.2413568110716100007)

## Other
The Part PS 3.3 of the DICOM Standard specifies the set of Information Object Definitions (IODs) which provide an abstract definition of real-world objects applicable to communication of digital medical information. The Attributes of an IOD describe the properties of a Real-World Object Instance. Related Attributes are grouped into [Modules](http://www.dabsoft.ch/dicom/3/C/) which represent a higher level of semantics documented in the Module Specifications found in Annex C of the DICOM Standard. Source: [leadtools](http://www.leadtools.com/sdk/medical/dicom-spec.htm).

This list are the modules of interest:
 * [Radiotherapy module](http://www.dabsoft.ch/dicom/3/C.8.8/) ([sup11](ftp://medical.nema.org/medical/dicom/final/sup11_ft.pdf‎)) -> <font color="red">NO</font>
 * [Waveform module](http://www.dabsoft.ch/dicom/3/C.10.8/) ([sup30](http://medical.nema.org/Dicom/supps/sup30_lb.pdf)) -> <font color="red">NO</font>

## Test data

 * NEMA [WG04](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG04): ftp access to different kind of DICOM data with jpeg, jpegls, jpeg2000...
 * Osirixs' [datasets](http://www.osirix-viewer.com/datasets/): a lot of example data sets (all encoded in JPEG2000 transfer syntax),
 * [gdcmData](http://sourceforge.net/apps/mediawiki/gdcm/index.php?title=General_questions#What_is_gdcmData_.3F): repository for their regression dashboard,
 * [nanodicom](https://github.com/nanodocumet/Nanodicom): see the 'samples' folder of this php DICOM toolkit,
 * [fruits](http://insideinsides.blogspot.com): Magnetic Resonance Imaging of Foods, retrieved some data some time ago, not sure it is still available
 * Demo data from the Research Study for Infants: [babymri](http://x.babymri.org/?53320924&.dcm) (no need to disable web security)
 * See the list of [aycan](http://www.aycan.de/lp/sample-dicom-images.html)
 * Washington University in St. Louis: 1996 RSNA test [datasets](http://erl.wustl.edu/research/dicom/imageindex.html)
 * The National Biomedical Imaging Archive of the NIH: [NBIA](https://imaging.nci.nih.gov/)
 * DICOM RT: [test data](http://code.google.com/p/dicompyler/downloads/detail?name=testdata.zip&can=2&q=) from [dicompyler](http://code.google.com/p/dicompyler/)
 * [Offis](http://dicom.offis.de/) display test [datasets](ftp://dicom.offis.de/pub/dicom/offis/software/mesa_cpi/)
 * [MVE](http://www.mve.info) test [datasets](http://www.mve.info/Download/)

## Links
 
 * DICOM is easy: [[http://dicomiseasy.blogspot.com.es/]]
 * David Clunie: [[http://www.dclunie.com/medical-image-faq/html/]]
 * Leadtools: [[http://www.leadtools.com/sdk/medical/dicom-spec.htm]]
 * Lookup: [[http://dicomlookup.com]] and [[http://www.dicomtags.com]]
 * GDCM: [[http://www.creatis.insa-lyon.fr/software/public/Gdcm/ConformanceSummary.html]] and [presentation](http://2011.rmll.info/IMG/pdf/gdcm.pdf)