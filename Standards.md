These are the standards that should be used when coding for this project.

 * Coding:  
  * http://javascript.crockford.com/code.html via the use of the [JSlint](http://www.jslint.com) Eclipse plugin and maintaining zero error/warning (see [[Developing with Eclipse]]),
  * No variables or functions should be defined in the global namespace, all should be in the `dwv` var,
  * Favour function expression (`a=function()`) rather than function declaration (`function a()`), see [link](http://javascriptweblog.wordpress.com/2010/07/06/function-declarations-vs-function-expressions/). It allows to put them in the global `dwv` object,
  * Use design patterns from [dofactory](http://www.dofactory.com/Patterns/Patterns.aspx) and [addyosmani](http://www.addyosmani.com/resources/essentialjsdesignpatterns/book/)
 * Testing: use of [QUnit](http://docs.jquery.com/QUnit),
 * Documenting: use of [jsdoc-toolkit](http://code.google.com/p/jsdoc-toolkit/)
  * see the tags [reference](http://code.google.com/p/jsdoc-toolkit/wiki/TagReference)
  * see the `jsdoc.conf` file for information on how to run it
 * Versioning: [Semantic Versioning](http://semver.org/)
 * Branching: try to follow some kind of [branching model](http://nvie.com/posts/a-successful-git-branching-model/)