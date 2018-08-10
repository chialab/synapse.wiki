In this section we will build our first Synapse application!

## Setup the project

First of all, let's create a new Synapse project:

```sh
mkdir synapse-sample && cd synapse-sample
npm init -y
npm install @chialab/synapse
```

We need a way to build our app and to serve it. To keep this example simple, we recommend to install `rna` cli tool (https://github.com/Chialab/rna-cli). Of course it is also possible to build and run a `synapse` app only with tools like `webpack` and `browser-sync`. `rna-cli` uses this tools: we created a cli that make run such commands (and more!) easy and fast, with zero configuration.

Let's install rna-cli
```sh
npm install -g @chialab/rna-cli
```

And add the following script to our `package.json`
```json
  "scripts": {
    "start": "rna install + build --output public/index.js + serve public/ --watch"
  },
```

## Setup the app

Now we can create our app base files
```sh
mkdir public && touch public/index.html
touch index.js
touch app.js
```
**public/index.html**
```html
<!DOCTYPE html>
<html>
    <body>
        <div id="twitter-sample"></div>
        <script src="index.js"></script>
    </body>
</html>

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
import ROUTES from 'config/routes.js';

export default class MyFirstApp extends App {
    
    get routeOptions() {
        return {
            base: '',
        };
    }

    get routeRules() {
        return ROUTES;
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

Run the app and navigate to `http://localhost:3000` to see it up!  
```sh
rna start
```

## Our First Page

Now we create our first pages and routes configuration to handle navigation.

Let's start creating routes

```sh
mkdir config && touch config/routes.js
```

**routes.js**
```js
import HomePage from '../pages/home-page.js';
import LoginPage from '../pages/login-page.js';

export default {
    '/hello-world': HomePage,
    '/': LoginPage,
};
```

And create the two pages we just imported on `routes.js`

```sh
mkdir pages
touch pages/home-page.js
touch pages/login-page.js
```
**home-page.js**
```js
import { PageViewComponent } from '@chialab/synapse';

export default class HomePage extends PageViewComponent {

    get template() {
        return <div> HOME PAGE </div>;
    }
}
```

**login-page.js**
```js
import { PageViewComponent } from '@chialab/synapse';

export default class LoginPage extends PageViewComponent {

    get template() {
        return <div> LOGIN PAGE </div>;
    }
}

Now if you navigate to `http://localhost:3000` you will see the LoginPage as expected, while navigating to `http://localhost:3000/hello-world` shows the HomePage. 

Our first synapse application is up with a first routing system and web pages! The next step could be learning more about [routing in synapse](https://github.com/Chialab/synapse/wiki/routing).