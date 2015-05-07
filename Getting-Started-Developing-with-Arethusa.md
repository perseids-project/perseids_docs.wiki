First, start with a stable release. Master contains work in progress, some of which might be broken, so starting with a tagged release is probably best.

Next, it's good to understand that all of Arethusa is designed around some key concepts:

* configurability
* plugins
* retrievers
* persisters

One way to understand these without being overwhelmed by complexity is to look at an existing plugin and think about how to use it as a base for another.  The [Comments Plugin](https://github.com/latin-language-toolkit/arethusa/blob/master/app/js/arethusa.comments.js) is a relatively simple one to start with.

1. Configuration

A plugin is added to the Arethusa interface by way of the configuration. The configuration to use when developing with Arethusa in stand-alone mode is the staging.conf.

Open staging.conf

Overall configuration for the app is in the ```main``` object

The plugins used in the interface are defined in the ```main.plugins``` array and the configuration for each plugin in the ```plugins``` object, keyed by plugin name. So, the comments configuration can be found in ```plugins.comments```

From this you can see that the Comments plugin defines a retriever it its configuration, called the ```Comments.Retriever```. And this retriever itself is configured with a resource, called ```arethusaServerComments```.

So where is the ```arethusaServerComments``` resources' configuration defined? If we search within perseids.json, we don't find this further.  But, we do see an object named ```resources``` and that includes an ```@include``` property which points at a file path ```resources/dev.json```.

Arethusa configuration is layered, and resources can be included by file or URL.

Opening ```resources/dev.json``` we now find an object named ```arethusaServerComments``` and it defines a ```route``` to retrieve a comments file, at a file path ```/examples/comments/:doc``` and a query parameter, ```doc```.  If you have imported the example data, you will find some files at that path, named by document id, and you can inspect them to see what a comments document is expected to look like.

2. Plugin



