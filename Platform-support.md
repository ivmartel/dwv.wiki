This page lists the platforms that were tested. If yours is not in the list, you can send me your specs and comments and I will add them to the list.

## Static
By static I mean desktops and laptops. The interaction is done with a mouse. Everything should run smoothly on modern machines. The limitations will be caused by the browsers. 

DWV v0.21 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [55.0.3](https://www.mozilla.org/en-US/firefox/55.0.3/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [61](https://chromereleases.googleblog.com/2017/09/stable-channel-update-for-desktop_21.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [48](http://blogs.opera.com/desktop/2017/09/convert-measurements-currencies-time-zones-opera-48/).
All this mainly under Microsoft Windows 7 and 10. As a general note, the fastest browser for DWV is Google Chrome. 

Notes:
 * Version 46 of Google Chrome seems stricter that the older ones. jquery-mobile cannot load for local pages, sending the error: `Uncaught SecurityError: Failed to execute 'replaceState' on 'History'`. To solve this, either launch from a web server or with the `--disable-web-security`. 'http' and 'https' cannot be mixed too, so you cannot open a DICOM file hosted in http from a viewer hosted in https (as for example the viewer on github and the babymri data). To fix this, change from 'https' to 'http' for the github viewer.

## Mobile
By mobile I mean phones and tablets. The interaction is done with one or more fingers. Best user experience with a minimum of a dual core at 1GHz with 1000MB of RAM.

DWV v0.21 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

## Notes
 * Firefox can create desktop shortcuts to websites, see [howto](https://support.mozilla.org/en-US/kb/create-desktop-shortcut-website).
 * Apples' [ibooks](http://en.wikipedia.org/wiki/IBooks) can include HTML widgets, [this](https://github.com/ivmartel/dwv/wiki/resources/dwv-0.6.0.wdgt.zip) is an example one with dwv and a DICOM image.
 * [Bookmarks](https://support.mozilla.org/en-US/kb/use-bookmarks-firefox-android) in Firefox for Android.
 * [Bookmarks](https://support.google.com/chrome/answer/2392063?hl=en) in Chrome Mobile ([Add to homescreen](https://developers.google.com/chrome/mobile/docs/installtohomescreen) in [Chrome beta](https://www.google.com/intl/en/chrome/browser/beta.html)).
 * [Add to homescreen](http://its.danebank.nsw.edu.au/?page_id=328) in Safari on iOS7.

## Links
 * Android: [version history](http://en.wikipedia.org/wiki/Android_version_history), [list of devices](http://en.wikipedia.org/wiki/List_of_Android_devices)
 * IOS: [general](http://en.wikipedia.org/wiki/IOS), [list of devices](http://en.wikipedia.org/wiki/List_of_iOS_devices)
 * Platform test websites: [saucelabs](https://saucelabs.com/) (free for open source, see [results](https://saucelabs.com/u/ivmartel)), [browserstack](http://browserstack.com/)

## Previous

### v0.15
**Static**: DWV v0.15 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [47.0.1](https://www.mozilla.org/en-US/firefox/47.0.1/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [51](http://googlechromereleases.blogspot.com.es/2016/07/stable-channel-update-for-chrome-os.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [38](http://www.opera.com/blogs/desktop/2016/07/opera-stable-38-0-2220-41-update/).
All this mainly under Microsoft Windows 7 and 10. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.14 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.14
**Static**: DWV v0.14 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [44.0.2](https://www.mozilla.org/en-US/firefox/44.0.2/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [49](http://googlechromereleases.blogspot.com.es/2016/03/stable-channel-update.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [35](http://www.opera.com/blogs/desktop/2016/03/quick-opera-stable-35-0-2066-92-update/).
All this mainly under Microsoft Windows 7 and 10. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.14 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.12
**Static**: DWV v0.12 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [41.0.2](https://www.mozilla.org/en-US/firefox/41.0.2/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [46](http://googlechromereleases.blogspot.com.es/2015/10/stable-channel-update.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [32](http://blogs.opera.com/desktop/2015/09/opera-32-privacy-is-a-universal-right-2/).
All this mainly under Microsoft Windows 7. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.12 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.11
**Static**: DWV v0.11 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [40.0.3](https://www.mozilla.org/en-US/firefox/40.0.3/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [45](http://googlechromereleases.blogspot.com.es/2015/09/stable-channel-update_15.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [32](http://blogs.opera.com/desktop/2015/09/opera-32-privacy-is-a-universal-right-2/).
All this mainly under Microsoft Windows 7. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.11 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.10
**Static**: DWV v0.10 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [38.0.5](https://www.mozilla.org/en-US/firefox/38.0.5/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [43](http://googlechromereleases.blogspot.com.es/2015/05/stable-channel-update_25.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [29](http://blogs.opera.com/desktop/2015/05/opera-stable-29-0-1795-60-update/).
All this mainly under Microsoft Windows 7. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.10 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.9
**Static**: DWV v0.9 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [36.0.1](https://www.mozilla.org/en-US/firefox/36.0.1/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [41](http://googlechromereleases.blogspot.com.es/2015/03/stable-channel-update.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [27](http://blogs.opera.com/desktop/2015/01/opera-27-computers-bookmarks-tabs-navigation-bar/).
All this mainly under Microsoft Windows 7. As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.9 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.8
**Static**: DWV v0.8 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [33.1](https://www.mozilla.org/en-US/firefox/33.1/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [39](http://googlechromereleases.blogspot.com.es/2014/11/stable-channel-update-for-chrome-os.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_11_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [26](http://blogs.opera.com/desktop/2014/10/update-opera-developer-26-0-1656-5/) (no release announce).
All this mainly under Microsoft Windows 7 and Fedora 20 (firefox and chrome). As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.8 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android and iOS Safari. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.7
**Static**: DWV v0.7 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [30.0](https://www.mozilla.org/en-US/firefox/30.0/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [35](http://googlechromereleases.blogspot.com.es/2014/06/stable-channel-update.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_10_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [22](http://blogs.opera.com/desktop/2014/06/opera-22-windows-mac-released-today-new-themes-silent-updates/).
All this mainly under Microsoft Windows 7 and Fedora 20 (firefox and chrome). As a general note, the fastest browser for DWV is Google Chrome. 

**Mobile**: DWV v0.7 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android and iOS Safari. DWV seems to have troubles with the Android Browser and IE mobile. Chrome for Android is the best choice, this version being very slow on Firefox for Android (see issue [#101](https://github.com/ivmartel/dwv/issues/101)). 

### v0.6
**Static**: DWV v0.6 should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/)).

Just in case, I tried: 
![Firefox](http://upload.wikimedia.org/wikipedia/en/thumb/e/e3/Firefox-logo.svg/20px-Firefox-logo.svg.png) Firefox [27.0](https://www.mozilla.org/en-US/firefox/27.0.1/releasenotes/), 
![Chrome](http://upload.wikimedia.org/wikipedia/commons/thumb/e/e2/Google_Chrome_icon_%282011%29.svg/20px-Google_Chrome_icon_%282011%29.svg.png) Google Chrome [33](http://googlechromereleases.blogspot.com.es/2014/02/stable-channel-update-for-chrome-os_24.html), 
![IE](http://upload.wikimedia.org/wikipedia/commons/thumb/2/2f/Internet_Explorer_10_logo.svg/20px-Internet_Explorer_10_logo.svg.png) Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), 
![Safari](http://upload.wikimedia.org/wikipedia/commons/thumb/c/cc/Safari_rounded.svg/20px-Safari_rounded.svg.png) Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and 
![Opera](http://upload.wikimedia.org/wikipedia/commons/thumb/5/5c/Opera_browser_logo_2013_vector.svg/20px-Opera_browser_logo_2013_vector.svg.png) Opera [19](http://blogs.opera.com/desktop/2014/01/opera-19-going-stable/).
All this mainly under Microsoft Windows 7 and Fedora 20 (firefox and chrome). As a general note, it seems the fastest browser for DWV is Google Chrome. Be careful with large mouse moves, then can trigger special select behaviour of the browser.

**Mobile**: DWV v0.6 should support the same browsers as jquery-mobile 1.4 ([list](http://jquerymobile.com/gbs/1.4/)).

I mainly tested with Google Chrome and Firefox for Android and iOS Safari. DWV seems to have troubles with the Android Browser and IE mobile. Again, Chrome for Android seems the best choice. 
