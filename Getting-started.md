In this section we will build our first Synapse application!
We are going to create a very simple Twitter clone with Synapse.

First of all, let's create a new Synapse project

## Setup the project

```sh
mkdir synapse-sample && cd synapse-sample
npm init -y
npm install @chialab/synapse
```

Setup webpack
```sh
npm install webpack webpack-cli --save-dev
```

**package.json snippet**
```json
{
  "devDependencies": {
    "babel-core": "^6.26.3",
    "babel-loader": "^7.1.5",
    "babel-plugin-transform-react-jsx": "^6.24.1",
    "babel-preset-env": "^1.7.0",
    "babel-preset-es2015": "^6.24.1",
    "webpack": "^4.16.5",
    "webpack-cli": "^3.1.0"
  },
  "dependencies": {
    "@chialab/synapse": "^2.3.6"
  }
}
```

Install all dependencies and set up webpack configuration files
```sh
npm install
```

**webpack.config.js**
```js
const path = require('path');
const webpack = require('webpack');

module.exports = {
    context: path.join(__dirname, 'app'),
    module: {
        rules: [
            {
                test: /\.jsx?$/,
                use: {
                    loader: 'babel-loader',
                },
            },
            {
                test: /\.css$/,
                use: [
                    'raw-loader',
                ],
            },
        ],
    },
    resolve: {
        modules: [
            path.join(__dirname, 'node_modules'),
        ],
    },
};

```

**.babelrc**
```js
{
    "presets": ["es2015"],
    "plugins": [
        ["transform-react-jsx", { "pragma": "IDOM.h" }]
    ]
}

```
## Setup the application

Now we can create our application files
```sh
touch index.js
```
Our entry point
**index.js**
```js
import TwitterApp from './app.js';
window.APP = new TwitterApp(document.body);
```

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

If we build and navigate we can already see a blank page (if not for the footer) with our HTML structure

```sh
npx webpack src/index.js -o dist/bundle.js && open dist/index.html
```

## Our first page
