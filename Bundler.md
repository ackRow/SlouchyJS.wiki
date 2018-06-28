* To get the project started quickly, each script was loaded in `index.html`

## Bundling and Transpiling

_Using proper modules would widely improve the code but some change would have to be done_

* For this I'm referring to the [TensorFlow JS Website](https://js.tensorflow.org/#getting-started)
> Add TensorFlow.js to your project using yarn or npm. Note: Because we use ES2017 syntax (such as `import`), this workflow assumes you are using a bundler/transpiler to convert your code to something the browser understands.

### Yarn
* Using yarn or npm to install TensorflowJS
```
$ yarn add @tensorflow/tfjs
```
* Importing tfjs in javascript file (such as `neural_net.js`)
```javascript
import * as tf from '@tensorflow/tfjs';
```

### Parcel