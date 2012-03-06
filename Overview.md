This is the product of much research and frustration. While existing boilerplates for [Backbone](http://backbonejs.org/) exist, they will often modify the Backbone core, don't have an integrated build system, or impose too much on your application's structure. This boilerplate attempts to improve that (while still coming with awesome defaults).

This helps you organize your application in a logical filesystem and develop Models, Collections, Views, and Routers inside modules. Build your application knowing you have efficient, compact code. Backbone Boilerplate extends on the versatile Backbone core, and helps developers manage their application. 

By default, the Backbone Boilerplate comes with the following goodies included:

* [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) - The best starting point for any front-end project
* [Grunt](https://github.com/cowboy/grunt) - A command line build tool for JavaScript projects
* [Module Pattern](http://weblog.bocoup.com/organizing-your-backbone-js-application-with-modules) - So we can keep our code organized and decoupled
* Filesystem Structure - A bit of guidance on how to start
* Sub Routers - Hooray for sane & pretty URLS
* Templating - 
* HTML5 History API - Out of the box, we route all *relative* URLs through your backbone application

---

## HTML5 Boilerplate

[The HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) is the best starting point for any front-end project. It comes baked in with a ton of features, including:

* It's HTML5 ready - you can use the new elements with confidence
* It's cross-browser compatible (all the way down through IE 6)
* It uses [Normalize.css](https://github.com/necolas/normalize.css) to make browsers render HTML elements consistently
* IE-specific classes for easier cross-browser control
* and much, much [more](https://github.com/h5bp/html5-boilerplate#readme)

## grunt.js

[Grunt](https://github.com/cowboy/grunt) is a relatively new, but awesome build tool. It's a CLI for javascript projects, allowing you to execute predefined tasks, like:

* **concat** to concatenate files
* **lint** to validate files with [JSHint](http://jshint.com)
* **min** to minify files with [UglifyJS](https://github.com/mishoo/UglifyJS/)
* **qunit** to run [QUnit](http://docs.jquery.com/QUnit#About) tests in a headless [Phantom JS](http://www.phantomjs.org/) instance
* **test** to run unit tests with [nodeunit](https://github.com/caolan/nodeunit)
* any test you [create](https://github.com/cowboy/grunt/blob/master/docs/tasks_creating.md)
* and much [more](https://github.com/cowboy/grunt#readme)

## Module Pattern

We are pushing for using the Module Pattern in your Backbone applications, so we can keep all of the parts of our application separate. We have an existing module for you in `app/modules/example.js`. The actual module definition function is located in `app/main.js`. You can create and reference modules with the same function call used there: `namespace.module("<module_name>")`.

Typically, a module contains a *single* Model/Collection/Router, along with many Views. So, the return object of a module is empty, except for a Views property that can be used to attach many Views to, like so:

    MyModule.Views.Main = Backbone.View.extend({ /* ... */ });
    MyModule.Views.Detailed = Backbone.View.extend({ /* ... */ });

Attaching Models/Collections/Routers happen on the same level of the module, like so:

    MyModule.Model = Backbone.Model.extend({ /* ... */ });
    MyModule.Router = Backbone.Router.extend({ /* ... */ });

## Filesystem Structure

While the built-in structure is very basic, it offers several advantages (such as isolation of concerns). We favor this approach because it keeps things in your codebase loosely coupled.

The structure is also fairly straightforward: application code and templates are placed inside the `app/` directory. The `main.js` file serves as the entry point into the application, initializes the routers, and defines the namespace.

All static assets are placed in the `assets/` directory. This is where the HTML5 Boilerplate files are included. All JS libraries go inside the `assets/js/libs/` directory, and any plugins you may be using go in `assets/js/plugins/`.

**Default Structure:**

    .
    ├── app
        ├── main.js
        ├── config.js
        ├── namespace.js
        ├── modules/
        └── templates/
           └── example.html
    ├── assets/
        ├── css/
        ├── img/
        └── js/
           ├── libs/
               ├── almond.js
               ├── backbone.js
               ├── jquery.js
               ├── require.js
               └── underscore.js
           └── plugins/
               └── use.js
    ├── build/
    ├── favicon.ico
    ├── index.html
    └── test/


## Sub Routers

Sub routers allow you to utilize routes within other modules. For example, if we have an `app.js` file that defines a router:

    app.Router = Backbone.Router.extend({
      initialize: function() {
        this.gallery = new Gallery.Router("gallery/")
      }
    })

    new app.Router()

And we also have a `gallery.js` file that, among other things, returns a module with a Router, like so:

    (function(Gallery) {

      var Helper = app.module("helper");

      Gallery.Router = Helper.SubRoute.extend({
        routes: {
        "": "list",
        "add": "add",
        "filter": "filter"
      }
    });

    })(app.module("gallery"));


We could now utilize routes like `/gallery/add` or `/gallery/filter`. To see this in action, check out [Tim Branyen's Gist](https://gist.github.com/1235317) on it.

## Templating

## HTML5 History API

Like mentioned previously, Backbone Boilerplate enables `pushState` out of the box. It also attaches a click handler (by way of a script in `app/main.js`) that will automatically route all of your *relative* URLS that are also defined in your `app.Router`, through your backbone application.

Any `absolute` URLS (like `http://google.com`) will be routed normally.