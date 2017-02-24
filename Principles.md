Synapse is a javascript framework which aims to develop web application using [DNA](https://dna.chialab.io/) components, adding a MVC pattern between the routing and the page rendering.

Synapse base classes are:
* App
* Factory
* Controller
* Model
* Component
* [Router](#router)
* Plugin

## Router
The Router class is the base of an App construction, because it rules the navigation, which is a key part in an MVC application. It is used to define navigation rules using the express syntax and it has a bunch of configuration options for node or browser use.

By default, Synapse will use the [chialab-router](https://www.npmjs.com/package/chialab-router), but any other Router class (with the same interface) can be defined.