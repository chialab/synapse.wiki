Every application have its own [Router](https://github.com/chialab/router-js) instance, which can optionally bound with the browser address bar in order to handle user navigation.

The configuration object of the Router can be returned by the `routerOptions` getter of the application class. The following options are available:

| **Option** | **Type** | **Default** | **Description** |
| --- | --- | --- | --- |
| base | `string` | `"/"` | The base pathname for the router. Navigation events are triggered starting from the `https://localhost/{base}/` route. |
| dispatch | `boolean` | `true` | Should trigger initial state. |
| bind | `boolean` | `true` | Should bind to the global `window.history` object. |
| triggerHashChange | `boolean` | `true` | Should trigger a new state if only hash has been changed. |
| parser | `Parser` | `Express` | The parser to use for route rules. By default, it uses the [Express-style](http://expressjs.com/en/guide/routing.html).  |

### Usage example
```js
import { App } from '@chialab/synapse';
import { PostsController } from './controllers/posts.js';

export default class BlogApp extends App {
    ...

    get routerOptions() {
        return {
            // the base routing url (can be `#` for browser with no History API support).
            base: '',
            // the navigation should be bound with the browser address bar.
            bind: true,
            // hash changes should trigger custom event and not a full navigation statement.
            triggerHashChange: true,
        };
    }

    get routerRules() {
        return {
            // the resolution of a route url can be an array with
            // 0 - the controller constructor
            // 1 - the controller method to use (`exec` is default)
            '/posts/create': [PostsController, 'create'],
            '/posts/:postid': [PostsController, 'getById'],
            // automatically bind the rule with Controller's `exec` method.
            '/post': PostsController,
            // bind the rule with an app's method
            '*': 'redirect',
        };
    }

    redirect() {
        // trigger a route navigation
        return this.navigate('/posts');
    }

    ...
}
```