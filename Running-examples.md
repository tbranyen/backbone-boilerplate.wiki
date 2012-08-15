Like all new tools, there is a learning curve before being super productive
with Backbone Boilerplate.  Many of us learn from tutorials, others by example.

All the examples use the `bbb` command, provided by 
[grunt-bbb](https://github.com/backbone-boilerplate/grunt-bbb).

## Initialize examples with the build tool

Before you can initialize any example applications using the build tool, you
will need to run:

``` bash
bbb init
```

inside an empty directory.  Once you have the base files installed you can
execute any of the init commands per project.

**Note:** The `init` command will not reset the filesystem; running it multiple
times may leave junk files lying around.

## Tutorial

``` bash
# Initialize the tutorial.
bbb init:tutorial

# Run the server.
bbb server
```

This will run the tutorial; simply open the link that appears in your Terminal
to view it.

## TodoMVC

The TodoMVC application was originally designed by [Jerome
Gravel-Niquet](https://github.com/jeromegn) and has since been turned into a
full [GitHub resource project](https://github.com/addyosmani/todomvc) by [Addy
Osmani](https://github.com/addyosmani).  It has since been adapted to utilize
the Backbone Boilerplate.

To initialize with bbb run:

``` bash
bbb init:todomvc
```

[Source on GitHub](http://github.com/backbone-boilerplate/todomvc)