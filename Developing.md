I recommend using Eclipse to develop dwv. Eclipse has plugins for javascript development (in the WebTools) that ease the code writing. Git, the version control used for dwv, is directly integrated in the IDE either by default or via a plugin (EGit). Eclipse project settings are available from the source root folder. These tips were made for Eclipse Juno (4.2, 06/2012) and Kepler (4.3, 06/2013).

## Eclipse

### Set up

* First download Eclipse Classic from [[http://www.eclipse.org/downloads/]],
* For Eclipse Juno:
 * Install the [[EGit|http://www.eclipse.org/egit]] extensions by typing [[http://download.eclipse.org/egit/updates]] in the `Help > Install New Software...` (selecting only `Eclipse EGit` is sufficient),
 * Install the `JavaScript Development Tools` from `The Eclipse Web Tools Platform (WTP)` extensions by typing [[http://download.eclipse.org/webtools/repository/juno/]] in the `Help > Install New Software...` (optionally add the `Web Page Editor (Optional)` for editing html),
* For Eclipse Kepler:
 * Install the `JavaScript Development Tools` from the `Web, XML, JavaEE and OSGi Entreprise Development` section by typing [[http://download.eclipse.org/releases/kepler/]] in the `Help > Install New Software...` (optionally add the `Eclipse Web Developer Tools` for editing html),,
* Install the [JSHint](http://www.jshint.com/) [eclipse plugin](http://github.eclipsesource.com/jshint-eclipse/) with this install link: [[http://github.eclipsesource.com/jshint-eclipse/updates/]]. Error messages are explained at [[http://jslinterrors.com/]].

### Download the code

* First set up your SSH settings by adding your signature file in the preferences (search for SSH2),
* Modify the Git `Default Repository folder` in the preferences (search for Git) to point to the folder where you want to do the checkout,
* Under the git view, click on the `Clone a Git Repository and add the clone to this view`,
* Paste the url given on the github front page for the ssh protocol, select the `ssh` protocol and click `Next`,
* Choose a branch and click `Next`,
* Verify the settings and click `Finish`.

You should now see the dwv tree in the list of repositories. Under the root source folder, you will find a `eclipse.epf` file that you can import. These settings allows to edit files all in the same way (spaces instead of tabs for example).


### Set up the javascript project

* You can now right click on the `Working directory` and choose `Import Projects`,
* Choose the `Import Existing Projects` and click `Next`,
* Select dwv and click `Finish`.

If you go to the Javascript view, you should now see the dwv project.

### Settings
To avoid getting errors from the external projects:

 * In the project properties, under `JavaScript > Include Path` tab `Source`, add `ext/` as an excluded path
 * For JSHint:
  * allow it for all `.js` files in all folders (resolves to `//*.js`)
  * exclude all `.js` files in the `ext` folder (resolves to `ext//*.js`)

### Branching
In eclipse, switch to the git view. Right click on `Branches > Local`, choose `Switch To > New Branch` and create a new local branch selecting `Merge` as a `Pull Strategy`. You can then push the branch to the main repository. You are now set to develop on your new branch. When ready, the simplest is to merge from the github website via a pull request. 

## Debugging

You can view html in Eclipse by double clicking on the `index.html` file or right click and then choose `Open With` then `Web Editor`. But browsers do provide better and very extensive debugging tools:

 * Chrome: {Settings Icon} > Tools > Developer tools (or `Ctrl + Shift + i`)
 * Firefox: {Firefox} > Web Developer > Inspector (or `Ctrl + Shift + i`, k for the Web Console)

Chrome allows to simulate touch events: in the `Developer tools` window, popup the `Drawer` from its button (top right) or press `Esc` and tick `Emulate touch screen` from its `Emulation` tab. Beware that this changes the way Chrome fires events, for example it stops sending `mousemove` events...

For the application behaviour, you have:
 * Firefox OS [Simulator](https://addons.mozilla.org/en-US/firefox/addon/firefox-os-simulator/) (see [howto](https://marketplace.firefox.com/developers/docs/firefox_os_simulator)): see [quick start](https://marketplace.firefox.com/developers/docs/quick_start)
 * Chrome application: see [building your first app](http://developer.chrome.com/apps/first_app.html)

[Same origin policy](http://en.wikipedia.org/wiki/Same-origin_policy) forbids pages on different domains to access each other. Browsers do have a switch to allow this (for development).
 * Google chrome: launch with `--disable-web-security` argument (see the [list](http://peter.sh/experiments/chromium-command-line-switches)).
 * Firefox: in about:config set `security.fileuri.strict_origin_policy` to false (see [fileuri.strict_origin_policy](http://kb.mozillazine.org/Security.fileuri.strict_origin_policy)).

Server can allowed to be accessed from externals by enabling [cross-origin resource sharing](http://en.wikipedia.org/wiki/Cross-origin_resource_sharing).

Regarding application cache:
 * [manifesto](http://manifesto.ericdelabar.com/) to check that all resources of the cache are present
 * `chrome://appcache-internals` to check what has been cached

## SSH
Github provides some help on [[working-with-key-passphrases|http://help.github.com/working-with-key-passphrases/]].

Github uses the Open-ssh2 format. These keys can be generated using the `ssh-keygen` command. On windows, if you have installed Git, you should have a `Git-bash` from which you can run the command. The full command is: `ssh-keygen -t rsa -C "tekkub@gmail.com"`. You can then paste the public part in your Github account settings. The EGit extension of Eclipse also allows you to create a key.

If you are using [[Tortoise-git|http://code.google.com/p/tortoisegit/]], you need to convert your Open-ssh2 key to the putty key format. You can do this using the `PuttyGen` software by opening your Open-ssh2 key and then saving it. Load the putty key in the `Pageant` application and you are ready to pull code!

## Release tasks
 1. Fix all current [issues](https://github.com/ivmartel/dwv/issues)
 1. Update the version number: [application.js](https://github.com/ivmartel/dwv/blob/master/src/application.js), [package.json](https://github.com/ivmartel/dwv/blob/master/package.json), [manifest.json](https://github.com/ivmartel/dwv/blob/master/manifest.json), [manifest.webapp](https://github.com/ivmartel/dwv/blob/master/manifest.webapp), [cache.manifest](https://github.com/ivmartel/dwv/blob/master/cache.manifest), [cache.m.manifest](https://github.com/ivmartel/dwv/blob/master/cache.m.manifest)
 1. Check that help information is in sync
 1. Check the [build status](https://travis-ci.org/ivmartel/dwv)
 1. Check [User stories](https://github.com/ivmartel/dwv/wiki/User-stories) visually on one test data (babymri for example)
 1. Check [DICOM support](https://github.com/ivmartel/dwv/wiki/DICOM-support) by loading the test [data](https://github.com/ivmartel/dwv/tree/master/data)
 1. Check [PACS support](https://github.com/ivmartel/dwv/wiki/PACS-support) by launching dwv in PACS software
 1. Check [Platform support](https://github.com/ivmartel/dwv/wiki/Platform-support) by launching dwv on different machine/browsers...
 1. Update demo website: [gh-pages](https://github.com/ivmartel/dwv/tree/gh-pages) branch
  * enable and check html web cache
  * check Firefox application 
  * check Chrome application
 1. Create release from [github releases](https://github.com/ivmartel/dwv/releases) (also creates a tag)
 1. Create [[Snapshots]]
 1. Add a post to the [[Blog]]