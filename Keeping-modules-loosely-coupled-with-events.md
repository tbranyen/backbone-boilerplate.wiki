Backbone-Boilerplate help you keep your module loosely coupled via the use of an EventManager.

> Many design patterns are actually solutions to the problem of tight coupling. If two components are tightly coupled, it means that one component has direct knowledge of the other in such a way that a change to one of the components often necessitates a change to the other component.  
> [ ... ]  
> Loose coupling is achieved by limiting each component’s knowledge of the larger system. In essence, every component needs to be as dumb as possible to ensure loose coupling. The less a component knows, the better off the entire system tends to be.  
> – [_Maintainable JavaScript_ by Nicholas C. Zakas (O'reilly)][1]

## Global EventManager

In Backbone-Boilerplate, this is achieved by encouraging the use of a global EventManager (an implementation of the pub/sub pattern). `app.js` extend [Backbone.Events][2] and expose the same API. For example:

```javascript
define([ 'app' ], function( app ) {
    app.on('global:event', function() {
        console.log('global:event was fired');
    });
});

define([ 'app' ], function( app ) {
    app.trigger('global:event');
});
```

A good practice to prevent naming collision is to `namespace` every global events you send like this `<namespace>:<event>`.

_Also note that from Backbone 0.9.9, the global `Backbone` is also an event manager and could be use the same way as `app.js` module event functionnality._

## Local EventManager

If you need more separation between your modules, you can always create local event manage inside your modules, for example:

```javascript
var eventManager = _.extend( {}, Backbone.Events );

new Parent({
    views: {
        ".child": new Child({ eventManager: eventManager });  
    }
});
```

Also, you may leverage [LayoutManager views' event bubbling][3] to manage UI based events.

## Sources
+ http://addyosmani.com/largescalejavascript/#mediatorpattern
+ http://fr.slideshare.net/nzakas/scalable-javascript-application-architecture-2012

[1]: http://shop.oreilly.com/product/0636920025245.do
[2]: http://backbonejs.org/#Events
[3]: https://github.com/tbranyen/backbone.layoutmanager/wiki/Events