In this section we will build our first Synapse application!
We are going to create a very simple Twitter clone with Synapse.

First of all, let's create a new Synapse project (hit 'ENTER' for every prompt after `npm init`):

```sh
mkdir synapse-sample && cd synapse-sample
npm init
npm install @chialab/synapse
```

And create our entry point
```sh
touch index.js
```

**index.js**
```js
import TwitterApp from './app.js';
window.APP = new TwitterApp(document.body);
```

And our main application:

**app.js**
```js
import { App } from '@chialab/synapse';
import { IDOM } from '@dnajs/idom';

import SessionFactory from './factories/session.js';

export default class TwitterApp extends App {
    
    get routeRules() {
        return ROUTES;
    }

    // see Router section in Documentation for further details
    get routeOptions() {
        return {
            base: '',
        };
    }

    // we render a static footer and a dynamic navigation div based on current location
    render() {
        return <div class="twitter-app">
            <div navigation />
            <footer>My Twitter App</footer>
        </div>;
    }
}

```