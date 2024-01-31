_If you are looking for release info, check out the [changelog](https://github.com/ivmartel/dwv/blob/develop/changelog.md)._

## :zany_face: Using TypeScript without TypeScript

A short text to explain last year's move for [v0.32](https://github.com/ivmartel/dwv/releases/tag/v0.32.0). The aim was to provide typings to help integrating dwv in typescript environments while benefiting from type checking. The first answer that comes to mind was to move all to typescript but I prefer following ECMAscript and browser available code rather than the one of a library. Another solution that I found online was: [using-typescript-without-typescript](https://puruvj.dev/blog/get-to-know-typescript--using-typescript-without-typescript). This is the path I took, while not completely implementing it since I wanted to maintain the jsdoc generation (for example not using the `typedefs` imports). As a reference of this strategy, I need to dig more into the [svelte](https://github.com/sveltejs/svelte) repo.

*Posted on January 31st, 2024*

## :octocat: Github blog post!!

[Open innovation will be the winning strategy for digital sovereignty and human progress in the new decade ](https://github.blog/2021-03-22-open-innovation-winning-strategy-digital-sovereignty-human-progress/) makes a reference to dwv and its integration in eSanjeevani (Indian National Telemedicine Service, see previous post).

*Posted on April 14th, 2021*

## :page_facing_up: DICOM viewer evaluation for the Indian National Telemedicine Service (eSanjeevani)

Nice evaluation of DICOM viewers (they chose dwv!): [Evaluation of Free, Open-source, Web-based DICOM Viewers for the Indian National Telemedicine Service (eSanjeevani)](https://www.researchgate.net/publication/342911895_Evaluation_of_Free_Open-source_Web-based_DICOM_Viewers_for_the_Indian_National_Telemedicine_Service_eSanjeevani) (July 2020). It is also a good list of missing feature!

*Posted on April 14th, 2021*

## :page_facing_up: DICOM viewer survey publication

I just came by this 2015 free publication where DWV is mentioned: [A Survey of DICOM Viewer Software to Integrate Clinical Research and Medical Imaging](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4788610/). 

*Posted on April 5th, 2018*

## :wrench: OpenEMR integration

DWV has been integrated in [OpenEMR](https://en.wikipedia.org/wiki/OpenEMR), an open source Electronic Medical Records (EMR) management software. 

See the 📰 release: [OpenEMR Releases Medical Image Viewing Support](http://www.openhealthnews.com/content/openemr-releases-medical-image-viewing-support) or this post on the OpenEMR blog: [OpenEMR Medical Image Viewer](https://www.open-emr.org/blog/post/medical-image-viewer/).

This is an initial basic integration of dwv 0.21, more to come! Here it is in their repo: [library/js/dwv](https://github.com/openemr/openemr/tree/master/library/js/dwv).

*Posted on March 29th, 2018*

## :tv: Evolution of dwv visualised
DWV is so old it has history! See [Evolution of dwv](https://www.youtube.com/watch?v=sEVukiBr0EI) by Landon Wilkins on youtube.

*Posted on November 10th, 2015*

## :wrench: Wordpress plugin
Just published the [DICOM Support](https://wordpress.org/plugins/dicom-support/) wordpress plugin! It allows to write a blog post and attach DICOM data and a viewer to it. See examples in the [dwvblog](http://dwvblog.co.nf/).

*Posted on October 22th, 2015*

## :page_facing_up: Evaluation of DICOM viewer software
This 'Evaluation of DICOM viewer software for workflow integration in clinical trials' [conference paper](http://proceedings.spiedigitallibrary.org/proceeding.aspx?articleid=2209781) makes an extensive comparison of DICOM viewers, including DWV!

*Posted on October 15th, 2015*

## :page_facing_up: DICOM viewers review
DWV is among the 5 DICOM Viewers for any practice ([link](http://technologyadvice.com/medical/blog/5-dicom-viewers/)) that were reviewed by technologyadvice.com.

*Posted on June 1st, 2015*

## :page_facing_up: Web Medical Image Atlas
Students from the Universidad Nacional Abierta y a Distancia of Bogotá published a paper about a [Open-Access Web-based Medical Image Atlas](http://www.sci.unal.edu.co/scielo.php?script=sci_arttext&pid=S1794-24702014000200003&lng=es&nrm=iso) using DWV.

*Posted on May 5th, 2015*

## :wrench: VeNOS
VeNOS, a Vendor Neutral Open Source DICOM Solution for Cloud-based Medical Image Sharing based on DWV was presented at this RSNA: see the [abstract](http://archive.rsna.org/2014/14006020.html) and the AuntMinnie [interview](http://www.auntminnie.com/index.aspx?sec=road&sub=pac_2014&pag=dis&itemId=108972).

*Posted on November 30, 2014*

## :wrench: Integration with OpenClinica
[Tomas Skripcak](https://github.com/toskrip) made a speech at the [OpenClinica](https://www.openclinica.com/) 2014 Conference last June ([OC14](https://community.openclinica.com/conference/oc14program)) about his work on integrating OpenClinica with different IT systems. One of them is the Conquest PACS using DWV as a web viewer. You can find the presentation [here](https://community.openclinica.com/sites/fileuploads/akaza/cms-community/Tomas%20Skripcak%20-%20Lessons%20learned.pdf).

*Posted on July 22, 2014*

## :books: I Do Imaging
DWV now has its entry in [idoimaging](http://idoimaging.com)! See the program [entry](http://idoimaging.com/program/417) and the related blog [post](http://idoimaging.com/blog/?p=401). There is even a dcm4chee PACS [server](http://data.idoimaging.com:8080/dcm4chee-web3/) set up from which you can launch DWV (user: guest, pass: guest). 

*Posted on May 5th, 2014*

## :wrench: Conquest DICOM software 1.4.17 released
Featuring DWV as a possible image viewer! See the [announce](http://ingenium.home.xs4all.nl/dicom.html) and the [thread](http://forum.image-systems.biz/viewtopic.php?f=33&t=18892&sid=c5617ea354cb618a98f6d6561afa5c6c) on the forum.

*Posted on June 3, 2013*

## :rocket: DWV in use!
Anindita9 talks about dwv on her blog: [dicom-viewer-in-html-5](http://anindita9.wordpress.com/2012/05/18/build-medical-radiology-dicom-viewer-in-html-5-jquery-for-iphone/). Found while searching for [dwv dicom](https://www.google.com/search?q=dwv+dicom) on Google.

*Posted on May 18, 2012*