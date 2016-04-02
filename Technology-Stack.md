## Client Side Libraries
| Name        | Features                           |
|-------------|------------------------------------|
| React       | View compositions, client side templating, one-way binding |
| react-router| Client side routing                |
| jQuery      | AJAX helpers, DOM manipulation     |
| Lodash      | Utility functions                  |
| I           | Client side localization           |
| DataEntry   | Forms validation strategy          | 
| Bootstrap   | HTML controls                      |

## Notes
The DataEntry library utilizes the [native Promise object](http://es6-features.org/#PromiseUsage), which at the time of this writing is a relatively recent specification and is not yet supported by some browsers (for example, IE 11). In order to support those browsers that don't implement the Promise specifications, it is therefore necessary to use an ES6-compatible polyfill.
The recommended Promise polyfill is [https://github.com/stefanpenner/es6-promise](https://github.com/stefanpenner/es6-promise).

## Development environment
* NodeJs
* Gulp command line interface (gulp-cli)
