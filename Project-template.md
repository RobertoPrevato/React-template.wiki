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
A live demo of the React-template application is [available here](http://robertoprevato.github.io/demos/react-template/index.html).

### Visiting the demo application
The code of the React-template demo application does not require a running web server in order to be used.
It is possible to open and test the demo application by opening the index.html inside the `httpdocs` directly in a browser, like shown in the below picture.

[![Visiting without server](http://robertoprevato.github.io/demos/react-template/images/test-without-server.png)](http://robertoprevato.github.io/demos/react-template/images/test-without-server.png)

In any case, it is recommended to work using a web server, to use a more realistic development environment.

[![Visiting using web server](http://robertoprevato.github.io/demos/react-template/images/test-with-server.png)](http://robertoprevato.github.io/demos/react-template/images/test-with-server.png)

The author's recommended way to quickly use a development web server, is to use the Python HttpServer module (requires Python 3 installed):
* `py -3 -m http.server 44660` (under Windows)
* `python3 -m http.server 44660` (under Linux)
 
Or, using Python 2.x:
* `py -2 -m SimpleHTTPServer 44660` (under Windows)
* `python -m SimpleHTTPServer 44660` (under Linux)

### Folder structure
| Folder          | Description         |
| --------------- |-------------------- |
| /cssrc/         | Contains client side source code and static files (styles, scripts, images) |
| /csbuild/tasks/ | Contains the definitions of Gulp tasks (for client side build) |
| /httpdocs/      | Generated folder that contains static files to be served to clients. Files in this folder should not be modified manually. |

It is possible to modify the name of the folders or their relative paths; modifying the /csbuild/tasks/public.js file and eventually the gulpfile.js file.

### Predefined Gulp tasks
The React-template includes the following Gulp tasks.

| Name          | Description         |
| ------------- |-------------|
| public&#8209;area   | Runs the clean, copy-static, public-less, public-watch, watch-less tasks. This task is to be used during development. |
| public&#8209;build  | Collects modules starting from the /scripts/areas/public/main.js file, managing require statements using browserify, transpile source JavaScript to EcmaScript2015 and converts React JSX files to real JavaScript, bundle and writes the files to the output directory      |
| public&#8209;watch  | Performs the same operations of the clean and the public-build tasks, also monitoring source code for automatically rebuilds upon change. |
| public&#8209;less   | Compiles the LESS code into CSS, for all the .less files directly contained by the /cssrc/styles/ folder shared style sheet and the style sheet dedicated to the public area of the web application. |
| copy&#8209;static   | Copies static files from the source folder to the output folder. This includes JavaScript libraries that do not require to go through the bundling process. This is intentional, because otherwise the build process becomes slower at each additional library. |
| clean         | Empties the output folder, deleting the files in it. This task is meant to delete files that are eventually removed from the source folder. |
| watch&#8209;less    | Watches the LESS files for changes, automatically building the CSS files upon change: for the shared styles and the public area styles. |

### What the React-template does not do
The React-template does not make assumptions about the server side web framework to be coupled with the proposed client side technology stack. Although, the names and organization of folders has been chosen to minimize the risk of name conflicts with other frameworks. For example, the csbuild folder stands for "client side build", and is named this way to avoid conflicts with the `build` folder of an ASP.NET MVC web application. Another example, is the folder structure that allows to separate the folder containing the built files from the folder containing the source code: a developer using Python Django web framework, would probably modify the Gulp tasks configuration to rename the `httpdocs` folder into `static`, since Python Django by default calls "static" the folder containing the static files to be served to clients.