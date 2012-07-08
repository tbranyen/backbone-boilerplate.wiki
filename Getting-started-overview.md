The Backbone Boilerplate has been designed and implemented for small to medium
sized projects.  It started as a boilerplate and has since evolved into a
robust development environment.  **Be that as it may, this is not an enterprise
framework.** Essentially if your application starts to exceed 1MB in source
(after optimizations), you will likely need to extend the defaults to
accomdate.

This is the product of significant research and frustration.  Developers who
have tried to configure RequireJS will appreciate the elegance of the
integration.  While other boilerplates for Backbone.js exist, they may:

* Modify library source code.
* Not have a build system.
* Not have example applications written utilizing it.
* Impose far too much on your structure.

## Whats included?

This project is build upon the hard work provided by the open source community.
Design decisions change frequently as this is a rapidly evolving field, this
means bundled libraries are subject to change.

### JavaScript

Web application development:

* [jQuery 1.7.2](http://jquery.com) - (DOM manip, AJAX, etc)
* [Lo-Dash 0.3.1](http://lodash.com) - (Functional utilities)
* [Backbone.js](http://backbonejs.org) - (Application structure)

Module management:

* [RequireJS](http://requirejs.org) - (Development module loader)
* [Almond](https://github.com/jrburke/almond) - (Production module loader)

View management:

* [LayoutManager](https://github.com/tbranyen/backbone.layoutmanager) -
  (Composite view manager)

### CSS

* [H5BP](http://html5boilerplate.com) - (Sane web application default styles)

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

``` unicode
.
├── app
│   ├── app.js
│   ├── config.js
│   ├── main.js
│   └── router.js
├── assets
│   ├── css
│   │   ├── h5bp.css
│   │   └── index.css
│   └── js
│       ├── libs
│       │   ├── almond.js
│       │   ├── backbone.js
│       │   ├── jquery.js
│       │   ├── lodash.js
│       │   └── require.js
│       └── plugins
│           └── backbone.layoutmanager.js
├── favicon.ico
├── grunt.js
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
