### Usage example
```js
import { App } from '@chialab/synapse';
import { PostsController } from './controllers/posts.js';

export class SampleApp extends App {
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