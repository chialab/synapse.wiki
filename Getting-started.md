In this section we will build our first Synapse application!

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
import MyFirstApp from './app.js';
window.APP = new MyFirstApp(document.body);
```

And our main application:

**app.js**
```js
import { App } from '@chialab/synapse';
import { IDOM } from '@dnajs/idom';

export default class MyFirstApp extends App {
    
    // see Router section in Documentation for further details
    get routeOptions() {
        return {
            base: '',
        };
    }

    // we render a static footer and a dynamic navigation div based on current location
    render() {
        return <div class="my-first-app">
            <div navigation />
            <footer>My First App</footer>
        </div>;
    }
}

```