This page details some PACS in which DWV was integrated, this via the Web Access to Dicom Object (WADO) protocol (see [[Dicom Support]]). By integrated, I mean that the PACS would handle the searching and once the data is found would allow the user to launch the viewer. 

Quick summary: [Conquest](#conquest) :white_check_mark:, [dcm4chee](#dcm4chee) :white_check_mark:, [Orthanc](#orthanc) :white_check_mark: (v0.8.0beta), [ClearCanvas](#clearcanvas) :x:.

## Conquest 
[Conquest](http://ingenium.home.xs4all.nl/dicom.html): _"a full featured DICOM server based on the public domain UCDMC DICOM code"_ ([entry](http://www.idoimaging.com/program/183) on idoimaging). License: Public Domain (see [medfloss](http://www.medfloss.org/node/93)).

Tested version: [1.4.17](http://forum.image-systems.biz/viewtopic.php?f=33&t=18892). See this [thread](http://forum.image-systems.biz/viewtopic.php?f=33&t=17196) on the Conquest forum and the issue [#15](https://github.com/ivmartel/dwv/issues/15). Operational since dwv `v0.3.0`.

To setup DWV, place the `resources/dwv-*.lua` script in the `webserver/viewers` folder and follow the instructions written in the [dwv-static.lua](https://github.com/ivmartel/dwv/blob/master/resources/dwv-static.lua) file.

Conquest installation details:
  * Under Fedora 18: [install under ubuntu linux](http://blog.kyodium.net/2010/10/install-conquest-on-ubuntu-1004.html) after [installing apache](http://www.howtoforge.com/installing-apache2-with-php5-and-mysql-support-on-fedora-17-lamp)
    * the g++ fedora package is called `gcc-c++`
    * the cgi-bin folder is in `/var/www` 
    * launching services is done using `systemctl`: for example `systemctl start httpd.service` and `systemctl start mysqld.service`
  * Under Windows7: 
    * using [wamp5](http://www.wampserver.com/) (install as admin, see [forum](http://forum.wampserver.com/read.php?1,88043)), the cgi bin folder is in `wamp/bin/apache/apache##/cgi-bin`
    * to launch the PACS: start the wamp service and run the `ConquestDICOMServer.exe`, you can then access the web interface at http://127.0.0.1/cgi-bin/dgate.exe?mode=top.

## Dcm4chee
[dcm4che](http://www.dcm4che.org/): _"DICOM archive and image manager, forming the server side of a PACS system"_ ([entry](http://www.idoimaging.com/program/360) on idoimaging). License: GPL (see [license](http://www.dcm4che.org/confluence/display/proj/license)).

Tested version: [2.17.1-mysql](http://sourceforge.net/projects/dcm4che/files/dcm4chee/2.17.1/dcm4chee-2.17.1-mysql.zip/download) with [JBOSS 4.2.3.GA](http://sourceforge.net/projects/jboss/files/JBoss/JBoss-4.2.3.GA/jboss-4.2.3.GA.zip/download), see the installation [manual](http://www.dcm4che.org/confluence/display/ee2/Installation). See this [thread](https://groups.google.com/forum/?hl=en&fromgroups=#!topic/dcm4che/I-99m7p4N4I) on the dcm4che Google group and the issue [#1](https://github.com/ivmartel/dwv/issues/1). Operational since dwv `v0.7.0`.

To setup DWV: 
 * you need to put a `dwv.war` in the dcm4chee deploy folder `server\default\deploy`. You can download it from the release page (since v0.7) or create it. To create the war file from the sources type `jar -cvf dwv.war *` at the root of the dwv repository. You can then access then it from [http://localhost:8080/dwv/viewers/mobile](http://localhost:8080/dwv/viewers/mobile), [http://localhost:8080/dwv/viewers/static](http://localhost:8080/dwv/viewers/static) or [http://localhost:8080/dwv/viewers/simple](http://localhost:8080/dwv/viewers/simple).
 * copy the weasis-pacs-connector [v4.0.0](http://sourceforge.net/projects/dcm4che/files/Weasis/weasis-pacs-connector/4.0.0/weasis-pacs-connector.war/download) and dcm4chee-web-dwv [v0.1](https://github.com/ivmartel/dcm4chee-web-dwv/releases/download/v0.1/dcm4chee-web-dwv.jar) in the deploy folder
 * From the JMX console [http://localhost:8080/jmx-console](http://localhost:8080/jmx-console) :
    * select `service=WebConfig` in the `dcm4chee.web` section,
    * set `WebviewerNames = dwv` (dwv should be in the `InstalledWebViewer`) or `WebviewerNames = ANY`,
    * check that `WebviewerBaseUrl = NONE`,
    * click the `Apply Changes` button.

You should now be able to directly launch dwv from the `Open Web Viewer` icon at the Patient, Series and Study level as for the [Weasis](http://www.dcm4che.org/confluence/display/WEA/Installing+Weasis+in+DCM4CHEE) web viewer (see [snapshot](http://www.dcm4che.org/confluence/download/attachments/16121882/screen1b.png)).

See the [dcm4chee users](http://www.dcm4che.org/confluence/pages/viewpage.action?pageId=393) for some example and some on-line test PACS:
 * [Cardiacatlas](https://cardiacatlas.org:8443/dcm4chee-web/) (see [data access](http://www.cardiacatlas.org/web/guest/data-access))
 * [dicom.vital-it.ch](http://dicom.vital-it.ch:8089/dcm4chee-web3/) (user/user)

Dcm4chee installation details:
  * Under Windows7:
    * Mysql provides a bundle including a server: [MySQL Community Server](http://www.mysql.com/downloads/mysql/)
    * to launch the PACS: start the MySQL56 service and then run the `run.bat` of the `bin` folder, you can then access the web interface at [http://localhost:8080/dcm4chee-web3](http://localhost:8080/dcm4chee-web3).

_Note_: to add data to the dcm4chee database, use (for example) `dcmsnd DCM4CHEE@localhost:11112 data`. The command is part of the [dcm4che2](http://sourceforge.net/projects/dcm4che/files/dcm4che2/) toolkit.

## Orthanc
[Orthanc](http://www.orthanc-server.com/): _"Orthanc aims at providing a simple, yet powerful standalone DICOM server. Orthanc can turn any computer running Windows or Linux into a DICOM store (in other words, a mini-PACS system). Its architecture is lightweight, meaning that no complex database administration is required, nor the installation of third-party dependencies."_ ([entry](http://www.idoimaging.com/program/409) on idoimaging). License: GPL (see Licensing on the [download](http://www.orthanc-server.com/download.php) page).

Tested version: 0.8.3 and 0.8.4. See this google group [thread](https://groups.google.com/forum/#!topic/orthanc-users/3UpChXyKCHI) and the issue [#110](https://github.com/ivmartel/dwv/issues/110). Operational since dwv `v0.8.0beta`.

The integration is done via the [DwvExplorer](https://github.com/ivmartel/DwvExplorer), an Orthanc plugin based on the default OrthancExplorer that launches dwv when you preview instances or series. See its [readme](https://github.com/ivmartel/DwvExplorer#dwvexplorer) for build and installation instructions.

Some key urls used in the plugin:
 * Get the list of Orthanc instances from [http://localhost:8042/instances](http://localhost:8042/instances)
 * Get the `ID` of the instance from `http://localhost:8042/instances/{instance}`
 * Load it in DWV with the following url: `index.html?input=http://localhost:8042/instances/{OrthancID}/file`

## ClearCanvas
[ClearCanvas](http://www.clearcanvas.ca): _"...dedicated to making medical imaging and informatics accessible to all by offering both free open source solutions as well as easy-to-use, affordable clinical solutions approved by regulatory agencies worldwide."_ ([entry](http://www.idoimaging.com/program/357) on idoimaging). The code is available on [github](https://github.com/ClearCanvas/ClearCanvas). License: GPL (see [license](https://github.com/ClearCanvas/ClearCanvas/blob/master/LICENSE.TXT)).

In progress: see issue [#22](https://github.com/ivmartel/dwv/issues/22).