Every application have its own [Router](https://github.com/chialab/router-js) instance, which can optionally bound with the browser address bar in order to handle user navigation.

## Configuration

### Router options

The configuration object of the Router can be returned by the `routerOptions` getter of the application class. The following options are available:

| **Option** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| base | `string` | `"/"` | The base pathname for the router. Navigation events are triggered starting from the `https://localhost/{base}/` route. |
| dispatch | `boolean` | `true` | Should trigger initial state. |
| bind | `boolean` | `true` | Should bind to the global `window.history` object. |
| triggerHashChange | `boolean` | `true` | Should trigger a new state if only hash has been changed. |
| parser | `Parser` | `Express` | The parser to use for route rules. By default, it uses the [Express-style](http://expressjs.com/en/guide/routing.html).  |

### Route rules
Rules can be defined in order to bind a specific url portion to a [Controller](Controller), a [Page](Page) or a class method, using the `routeRules` getter.

When a rule is bound with a Controller constructor (or a Page), a new instance of the Controller is created for every navigation which match with the rule. Then, the current navigation is resolved using the `exec` method of the Controller. Otherwise, a custom method to use can be specified.

The resolution method will receive URL parameters as arguments. For example, when `/post/123` matches the rule `/posts/:id`, the method will receive `123` as first argument.

If something goes bad during the routing cycle (for example, a `Promise` rejectes or an `Error` has been thrown), the `error` method of the App will be called.

When the Url does not match any rule, the application `notFound` method is automatically executed. In order to prevent this behaviour, just add a route rule for `"*"` at the end of the `routeRules` object, in order to intercept all routes which does not match with the previous rules.

**⚠️ Order is important! ⚠️**

As the specificity of the rules can not be determined, the rules order will be used by the Router, starting from the first item of the rules until the latest.

## Usage example
```js
import { App } from '@chialab/synapse';
import { PostsController } from './controllers/posts.js';

export default class BlogApp extends App {
    ...

    get routerOptions() {
        return {
            // the whole url pathname will be used for navigation
            base: '/',
            // the navigation should be bound with the browser address bar
            bind: true,
            // hash changes should trigger custom event and not a full navigation statement
            triggerHashChange: false,
        };
    }

    get routerRules() {
        return {
            // use the PostController's `create` method to resolve the navigation
            '/posts/create': [PostsController, 'create'],
            // The `getById` will receive the post id as argument
            '/posts/:postid': [PostsController, 'getById'],
            // automatically bind the rule with Controller's `exec` method.
            '/post': PostsController,
            // bind all other match with an app's method
            '*': 'home',
        };
    }

    home() {
        // trigger a route navigation
        return this.navigate('/posts');
    }

    ...
}
```

## Application methods

* [`beforeRoute`](./App#beforeRoute) Executed before the Controller `exec` method. It can manipulate URL parameters
* [`afterRoute`](./App#afterRoute) Executed after the Controller resolution
* [`navigate`](./App#navigate) Trigger a navigation
* [`refresh`](./App#refresh) Refresh the application state (does not refresh the browser state)
* [`backState`](./App#backState) Step back a state in the navigation history
* [`forwardState`](./App#forwardState) Step forward a state in the navigation history

Here is a drawing of the routing cycle:
![Routing cycle](https://docs.google.com/drawings/d/e/2PACX-1vT7J7PJOqoN3QYIn3JcztjaHwruXIxbU7pDVy-brhr7eGTv9CSGAd39EURke8dUP83Yd3YMXs2FB3rE/pub?w=960&h=1237)

## Programmatically usage

The router instance is accessibile through the `router` property of the app instance. It can be used to use router's private methods, to stop and restart the navigation listeners or to dynamically add and remove route rules. Please refer to the [Router documentation](https://github.com/Chialab/router-js/wiki).