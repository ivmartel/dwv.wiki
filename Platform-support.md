This page lists the platforms that were tested. If yours is not in the list, you can send me your specs and comments and I will add them to the list.

## Static
By static I mean desktops and laptops. The interaction is done with a mouse. Everything should run smoothly on modern machines. The limitations will be caused by the browsers. 

Regarding DWV v0.5, it should support the same browsers as jquery 2.x ([list](http://jquery.com/browser-support/)) and jquery-ui 1.10.x ([list](http://jqueryui.com/browser-support/))  but just in case, I tried: Firefox [26.0](https://www.mozilla.org/en-US/firefox/26.0/releasenotes/), Google Chrome [31](http://googlechromereleases.blogspot.com.es/2013/12/stable-channel-update-for-chrome-os_18.html), Microsoft Internet Explorer [11](http://blogs.msdn.com/b/ie/archive/2013/11/07/ie11-for-windows-7-globally-available-for-consumers-and-businesses.aspx), Safari [5.1.7](http://www.apple.com/pr/library/2010/06/07Apple-Releases-Safari-5.html) (no local files load) and Opera [12.16](http://www.opera.com/docs/changelogs/unified).
All this mainly under Microsoft Windows 7 and Fedora 20 (firefox and chrome). As a general note, it seems the fastest browser for DWV is Chrome. Be careful with large mouse moves, then can trigger special select behaviour of browser.

Notes:
 * The desktop chrome has the concept of [chrome apps](http://developer.chrome.com/apps/about_apps.html) available from the [chrome webstore](https://chrome.google.com/webstore). DWV can loaded as such but not from the chrome store, see this [paragraph](http://developer.chrome.com/apps/first_app.html#five) on how to set it up.
 * dwv is available from the Mozilla Marketplace: [dwv app](https://marketplace.firefox.com/app/dwv/)
 * Firefox can create desktop shortcuts to websites, see [howto](https://support.mozilla.org/en-US/kb/create-desktop-shortcut-website).

## Mobile
By mobile I mean phones and tablets. The interaction is done with a finger.

| Id | Type | Brand | Name | CPU | Cores | GHz | RAM (MB) | OS | Browser | v0.3 |
|----|------|-------|------|-----|-------|-----|----------|----|---------|----------|
| Tonio | phone | Samsung | [Galaxy Nexus](http://en.wikipedia.org/wiki/Galaxy_Nexus) | ARM Cortex | 2 | 1.2 | 1024 | Android 4.0.4 | Android Chrome | OK |
| Ainex | phone | Apple | [IPhone 5](http://en.wikipedia.org/wiki/Iphone_5) | Apple ARM | 2 | 1.3 | 1000 | IOS 6 | Safari 6 | OK |
| Enroc | phone | Sony | [Xperia Neo V](http://en.wikipedia.org/wiki/Sony_Ericsson_Xperia_neo_V) | Qualcomm S2 | 1 | 1 | 512 | Android 4.0.4 | Android Chrome | OK |
| Aivilo | phone | Sony | [Xperia J](http://en.wikipedia.org/wiki/Sony_Xperia_J) | Qualcomm S1 | 1 | 1 | 512 | Android 4.1.2 | Android Chrome | OK |

| Id | Type | Brand | Name | CPU | Cores | GHz | RAM (GB) | OS | Browser | v0.3 |
|----|------|-------|------|-----|-------|-----|----------|----|---------|----------|
| Jaja | tablet| Samsung | [Galaxy Tab 2 10.1](http://en.wikipedia.org/wiki/Samsung_Galaxy_Tab_2_%2810.1%29) | Texas Inst OMAP | 2 | 1 | 1000 | Android 4.0 | Android Chrome | OK with downloaded chrome, problems with Firefox |
| Ainex | tablet| Apple | [IPad Retina](http://en.wikipedia.org/wiki/IPad_%284th_generation%29) | Apple Swift | 2 | 1.4 | 1000 | iOS 6 | Safari | OK | 
| Coil | tablet| ACER | [Icona A500](http://en.wikipedia.org/wiki/Acer_Iconia_Tab_A500) | NVIDIA tegra 2 | 2 | 1 | 1000 | Android 4.0.3 | Android Chrome | OK with downloaded chrome, problems with Firefox | 

Notes:
 * [Bookmarks](https://support.mozilla.org/en-US/kb/use-bookmarks-firefox-android) in Firefox for Android.
 * [Bookmarks](https://support.google.com/chrome/answer/2392063?hl=en) in Chrome Mobile ([Add to homescreen](https://developers.google.com/chrome/mobile/docs/installtohomescreen) in [Chrome beta](https://www.google.com/intl/en/chrome/browser/beta.html)).
 * [Add to homescreen](http://its.danebank.nsw.edu.au/?page_id=328) in Safari on iOS7.

## Links
 * Android: [version history](http://en.wikipedia.org/wiki/Android_version_history), [list of devices](http://en.wikipedia.org/wiki/List_of_Android_devices)
 * IOS: [general](http://en.wikipedia.org/wiki/IOS), [list of devices](http://en.wikipedia.org/wiki/List_of_iOS_devices)
 * Platform test websites: [saucelabs](https://saucelabs.com/) (free for open source), [browserstack](http://browserstack.com/)

