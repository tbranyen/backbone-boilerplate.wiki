This is the product of much research and frustration. While existing
boilerplates for [Backbone](http://backbonejs.org/) exist, they will often
modify the Backbone core, don't have an integrated build system, or impose too
much on your application's structure. This boilerplate attempts to improve that
(while still coming with awesome defaults).

This helps you organize your application in a logical filesystem and develop
Models, Collections, Views, and Routers inside modules. Build your application
knowing you have efficient, compact code. Backbone Boilerplate extends on the
versatile Backbone core and helps developers manage their application. 

By default, the Backbone Boilerplate comes with the following goodies included:

* [HTML5 Boilerplate](https://github.com/h5bp/html5-boilerplate) - The best starting point for any front-end project
* [Grunt](https://github.com/cowboy/grunt) - A command line build tool for JavaScript projects
* [Modular structure](http://weblog.bocoup.com/organizing-your-backbone-js-application-with-modules) - So we can keep our code organized and decoupled
* Filesystem Structure - A bit of guidance on how to start
* Templating - 
* HTML5 History API - Out of the box, we route all *relative* URLs through your backbone application

## Modular structure

We are pushing for using modules in your Backbone applications, so
we can keep all of the parts of our application separate. We have an existing
module for you in `app/modules/example.js`. The actual module definition
function is located in `app/main.js`. You can create and reference modules with
the same function call used there: `namespace.module("<module_name>")`.

## Filesystem structure

While the built-in structure is very basic, it offers several advantages (such
as isolation of concerns). We favor this approach because it keeps things in
your codebase loosely coupled.

The structure is also fairly straightforward: application code and templates
are placed inside the `app/` directory. The `main.js` file serves as the entry
point into the application, initializes the routers, and defines the namespace.

All static assets are placed in the `assets/` directory. This is where the
HTML5 Boilerplate files are included. All JS libraries go inside the
`assets/js/libs/` directory, and any plugins you may be using go in
`assets/js/plugins/`.

**Default structure:**

``` bash
.
├── app
│   ├── config.js
│   ├── main.js
│   ├── modules
│   ├── namespace.js
│   └── templates
├── assets
│   ├── css
│   ├── img
│   └── js
│       ├── libs
│       └── plugins
├── build
├── favicon.ico
├── index.html
└── test
    ├── jasmine
    └── qunit
```

## HTML5 History API

Like mentioned previously, Backbone Boilerplate enables `pushState` out of the
box. It also attaches a click handler (by way of a script in `app/main.js`)
that will automatically route all of your *relative* URLS that are also defined
in your `app.Router`, through your application.

Any `absolute` URLS (like `http://google.com`) will be routed normally, along
with any links that contain the `data-bypass` attribute.
