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

## Filesystem structure

The structure is fairly straightforward.  Application code and templates
are placed inside the `app/` directory. The `main.js` file serves as the entry
point into the application.  It sets up the application and initializes the
`Router`.  Load all application-wide logic inside the `app.js` file, this is
loaded before any other part of the application (including main.js).

All static assets are placed in the `assets/` directory.  Third-party
JavaScript and CSS, images, and vendor files go here.

The `test/` directory contains two different testing harnesses, Jasmine and
QUnit.  These are both fully wired up to work immediately with your
application.  You can run either from the browser, by opening the respective
`index.html` file contained within.

`index.html` is your single point of entry to the application and since HTML5
pushState is enabled all `404` requests will automatically forward to this page
to enable client side routing.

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
