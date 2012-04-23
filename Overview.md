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
* [Modules](http://weblog.bocoup.com/organizing-your-backbone-js-application-with-modules) - So we can keep our code organized and decoupled
* Filesystem Structure - A bit of guidance on how to start
* HTML5 History API - Out of the box, we route all *relative* URLs through your backbone application

## Modules

Modules are defined using the AMD specification. This helps keep parts of the
application separate. There is an example module for reference in
`app/modules/example.js`. To make it easier to create a reusable module object
the function `namespace.module` exists and will create a new reusable object.

By default the object this function creates will look like this:

`{ Views: {} }`

You can pass additional properties to the `module` function if would you like
other defaults.

``` javascript
var Module = namespace.module({ Models: {}, Collections: {} });
```

Would produce the following object:

`{ Models: {}, Collections: {}, Views: {} }`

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

```unicode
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
