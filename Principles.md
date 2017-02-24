Synapse is a javascript framework which aims to develop web application using [DNA](https://dna.chialab.io/) components, adding a MVC pattern between the routing and the page rendering.

## Core concepts

* ES6 Classes and Modules
* Class initialization
* Dependencies Injection
* Mixins
* Declarative over Imperative
* DNA

## Core classes

* [App](#app)
* [Factory](#factory)
* Controller
* Model
* Component
* [Router](#router)
* Plugin

### App

The App class is the collector of controllers, factories, models, components and views. It also defines error handling, navigation rules and factories.

Every child of an App instance is strictly referenced with the instance itself. So multiple application can be defined in the same page.

### Factory

The Factory class creates singletons that can be easily injected in (and shared with) other classes (other Factories too) and with super powers like callbacks methods (`on`, `off`, `trigger`) for a full event-driven communication between application parts.

### Router
The Router class is the base of an App construction, because it rules the navigation, which is a key part in an MVC application. It is used to define navigation rules using the express syntax and it has a bunch of configuration options for node or browser use.

By default, Synapse will use the [chialab-router](https://www.npmjs.com/package/chialab-router), but any other Router class (with the same interface) can be defined.

See the [Routing](routing) section for more info.