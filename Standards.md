These are the standards that should be used when coding for this project.

 * Code:  
  * [crockford](http://javascript.crockford.com/code.html) or [google](http://google-styleguide.googlecode.com/svn/trunk/javascriptguide.xml) via the use of the JShint Eclipse plugin and maintaining zero error/warning (see [[Developing]]),
  * No variables or functions should be defined in the global namespace, all should be in the `dwv` var,
  * Favour function expression (`a=function()`) rather than function declaration (`function a()`), see [link](http://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/). It allows to put them in the global `dwv` object,
  * Use design patterns from [dofactory](http://www.dofactory.com/Patterns/Patterns.aspx) and [addyosmani](http://www.addyosmani.com/resources/essentialjsdesignpatterns/book/)
 * Test:
  * use of [QUnit](http://docs.jquery.com/QUnit),
 * Continuous integration using [travis-ci](https://travis-ci.org): builds using [node](http://nodejs.org/) (see `.travis.yml`) and [npm](https://npmjs.org/) (Node Packaged Modules). Travis executes `npm install` that reads the `package.json` file and then runs `npm test`. This test target is configured to run a task runner called [Grunt](http://gruntjs.com/) which is configured with the `Gruntfile.js` file. In turn, Grunt will run:
  * [grunt-contrib-qunit](https://github.com/gruntjs/grunt-contrib-qunit) that allows to run qunit tests using a headless [PhantomJS](http://phantomjs.org/) instance ([webkit](http://www.webkit.org/) without a gui, the [gecko](https://developer.mozilla.org/en-US/docs/Mozilla/Gecko) one, [slimerjs](http://slimerjs.org/), is not integrated to date).
  * [grunt-contrib-jshint](https://github.com/gruntjs/grunt-contrib-jshint) that lints the code
  * [grunt-contrib-concat](https://github.com/gruntjs/grunt-contrib-concat) that concatenates a list of files together
  * [grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify) that minifies the code
    The result will be pushed to the gh-pages branch using the script described [here](http://sleepycoders.blogspot.se/2013/03/sharing-travis-ci-generated-files.html) (note, to encrypt the github token you need to install travis. For windows, see [rubyinstaller](http://rubyinstaller.org/downloads/), download the ruby installer and the dev kit (install it with `ruby dk.rb init` and `ruby dk.rb install`).
 * Documentation: use of [jsdoc-toolkit](http://code.google.com/p/jsdoc-toolkit/)
  * see the tags [reference](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference)
  * see the `jsdoc.conf` file for information on how to run it
 * Versioning: [Semantic Versioning](http://semver.org/)
 * Branch: try to follow some kind of [branching model](http://nvie.com/posts/a-successful-git-branching-model/)