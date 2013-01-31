Backbone has a major deficiency when it comes to managing Views effectively.  Even at a low level it provides no facilities for loading external templates, using any template engine, nesting Views, swapping Views, View cleanup, etc.

In order to provide developers with defaults to make development easier, the [Backbone.LayoutManager](https://github.com/tbranyen/backbone.layoutmanager) library has been directly integrated.  Many developers, however, have reported success using an alternative library called [Backbone.Marionette](https://github.com/marionettejs/backbone.marionette).  This can be configured with Backbone Boilerplate using the following [guide](https://github.com/marionettejs/backbone.marionette/wiki/Integrate-backbone-boilerplate-and-backbone.marionette).

## Getting started ##
View design and structure will make significantly more sense after reading the documentation for LayoutManager.  https://github.com/tbranyen/backbone.layoutmanager/

### The `useLayout` method ###

The `useLayout` method found on the `app` object will find the `<div class="main"></div>` from the `index.html` file and turn it into a LayoutManager `Backbone.Layout` instance.  This allows you to structure global markup and template logic inside of that main `<div/>` and attach nested Views directly.

#### Example #####

This creates a sample application layout where placeholders determine where new Views will be inserted.

``` html
<!-- Application layout. -->
<div class="main">
  <header></header>
  <aside></aside>
  <section id="content"></section>
  <footer></footer>
</div>
```
LayoutManager offers several methods to insert and set nested Views.  If you wanted to add a generic View to the `<header></header>` you could do something like...

*Inside router.js*
``` javascript
// Inside the index route.
index: function() {
  // Use the layout defined above, create a new Backbone.View and insert it
  // into the header, and then render.
  app.useLayout().setView("header", new Backbone.View({
    tagName: "span",

    // Add some content to the header
    beforeRender: function() {
      this.$el.html("Hello!");
    }
  })).render();
}
```

Later on if you wished to reference that created layout, you could simply use `app.layout`.