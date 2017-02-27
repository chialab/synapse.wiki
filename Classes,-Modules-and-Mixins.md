Synapse is built on the top of ES2015 specifications of classes and modules, which improve code readability and application scaffolding.

Thanks to this code features, Synapse is trying to move away from the monolithic trap in order to let the maintainers to improve interoperability and the app developer to choose which features include in the project.

Mixins are very useful for this aim: Synapse provides a set of feature-scoped classes which mixes with some other main classes like Controllers, Models, Factories and more. Applications which are using Synapse can extends library's classes using class inheritance or mixin functions.

## Class inheritance

This is a code feature. Thanks to class implementation in JavaScript, the prototype can be extended with class inheritance:
```js
import { Controller } from '@chialab/synapse';

// the SampleController inherit all Controller's properties and methods
class SampleController extends Controller {
    // and it can extend them
    constructor(...args) {
        super(...args);
        this.customProperty = 0;
    }
    
    exec(...args) {
        return super.exec(...args)
            .then(() => {
                this.customProperty++;
                return Promise.resolve();
            });
    }
}
```

> [Here](https://developer.mozilla.org/docs/Web/JavaScript/Reference/Classes) is a more complete class explanation by MDN.