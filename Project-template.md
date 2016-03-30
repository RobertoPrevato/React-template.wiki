# React-template
This project template is an application skeleton for React web applications using ES6 transpilation and Gulp task runner.
It contains a sample application and is preconfigured to offer integration with Gulp, for common tasks.

The project template offers an example of client side technology stack, featuring:
* Integration with Gulp task runner
* Transpilation of code from ES6 to ES5
* Gulp watch task, to monitor files for changes and automatically bundle the code during development
* Fast JavaScript bundling, using watchify together with browserify
* Strategy to organize the source code (both JavaScript and LESS), into logical areas
* Example of client side routing, using [react-router](https://github.com/reactjs/react-router)
* Client side localization strategy
* Integration with [Bootstrap](http://getbootstrap.com/)
* Strategy to display preloaders and error panels
* Example of React components definition, using ES6 class
* Compilation of LESS code into CSS
* Application wise, declarative and asynchronous forms validation strategy, using [Dataentry](https://github.com/RobertoPrevato/DataEntry)

## Live demo
A live demo of the React-template application is [available here](http://ugrose.com/content/demos/react-template/index.html).

### Visiting the demo application
The code of the React-template demo application is written in such a way to not require a running web server, in order to be visited.
It is possible to open and test the demo application by opening the index.html inside the `httpdocs` directly in a browser, like shown in the below picture.
[![Visiting without server](http://ugrose.com/content/demos/react-template/images/test-without-server.png)](http://ugrose.com/content/demos/react-template/images/test-without-server.png)

In any case, it is recommended to work using a web server, to use a more realistic development environment.
[![Visiting using web server](http://ugrose.com/content/demos/react-template/images/test-with-server.png)](http://ugrose.com/content/demos/react-template/images/test-with-server.png)

The author's recommended way to quickly use a development web server, is to use the Python HttpServer module (requires Python 3 installed):
* `py 3 -m http.server 44660` (under Windows)
* `python3 -m http.server 44660` (under Linux)

### Folder structure
* **/cssrc/** Folder containing client side source code and static files (styles, scripts, images)
* **/csbuild/tasks/** Contains the definitions of Gulp tasks (for client side build)
* **/httpdocs/** Folder that contains static files to be served to clients
* **/httpdocs/scripts/** Folder that contains built JavaScript
* **/httpdocs/styles/** Folder that contains CSS files
* **/httpdocs/images/** Folder that contains images

It is possible to modify the name of the folders or their relative paths; modifying the /csbuild/tasks/public.js file and eventually the gulpfile.js file.