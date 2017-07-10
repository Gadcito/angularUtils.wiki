Welcome to the angularUtils wiki!


 angular-ui-utils 
UI.Utils Build Status
The companion suite for AngularJS

Requirements

AngularJS
Usage

You can get it from Bower

# All the modules 
bower install angular-ui-utils\#bower
 
# A specific module 
# bower install angular-ui-utils\#bower-<moduleName> 
bower install angular-ui-utils\#bower-event
bower install angular-ui-utils\#bower-keypress
...
 
# A specific version 
bower install angular-ui-utils\#v0.0.4
# A specific module version 
bower install angular-ui-utils\#event-0.0.4
bower install angular-ui-utils\#keypress-0.0.4
...
 
# If you want the sources with it 
bower install angular-ui-utils
# or for a specific source version 
bower install angular-ui-utils\#src0.0.4
This will copy the UI.Utils files into a bower_components folder, along with its dependencies. Load the script files in your application:

<script type="text/javascript" src="bower_components/angular/angular.js"></script>
<!-- for all the modules -->
<script type="text/javascript" src="bower_components/angular-ui-utils/ui-utils.js"></script>
 
<!-- or just specific one-->
<script type="text/javascript" src="bower_components/angular-ui-event/event.js"></script>
<script type="text/javascript" src="bower_components/angular-ui-keypress/keypress.js"></script>
<!-- ... -->
Add the specific modules to your dependencies, or add the entire lib by depending on ui.utils

angular.module('myApp', ['ui.keypress', 'ui.event', ...])
// or if ALL modules are loaded along with modules/utils.js 
var myAppModule = angular.module('MyApp', ['ui.utils']);
Each directive and filter is now it's own module and will have a relevant README.md in their respective folders

Development

We use Karma and jshint to ensure the quality of the code. The easiest way to run these checks is to use grunt:

npm install -g grunt-cli
npm install && bower install
grunt
The karma task will try to open Firefox and Chrome as browser in which to run the tests. Make sure this is available or change the configuration in test\karma.conf.js

Grunt Serve
We have one task to serve them all !

grunt serve
It's equal to run separately:

grunt connect:server : giving you a development server at http://127.0.0.1:8000/.

grunt karma:server : giving you a Karma server to run tests (at http://localhost:9876/ by default). You can force a test on this server with grunt karma:unit:run.

grunt watch : will automatically test your code and build your demo. You can demo generation with grunt build:gh-pages.



SIMPLE PAGINATION IN ANGULARJS

Try to imagine AngularJS without the ng-repeat directive. Life would be so hard, huh? but even as easy and natural as it is to loop through a collection using the ng-repeat directive, some questions pop up.

Questions like:

“What if the collection I need to loop through is massive?
What if I only need to display a certain number of items per page?”
The only logical answer to these questions is to implement pagination.

There are several ways of implementing pagination in AngularJS. You might decide to get your hands dirty and write some code to do the trick. Before you do that, what if the AngularJS team already provided a native angular directive to handle pagination? That would have been awesome! . Sorry to break your heart…They didn’t, someone else did! 

http://serrurier-paris-urgent.com/
http://vitrier-paris-urgent.com/
http://plombier-sos.com/