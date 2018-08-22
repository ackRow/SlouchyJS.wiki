_Although deep learning could be done without using `TensorFlow`, this 2 years old open source framework backed by Google is a guarantee of quality and performance_

## TensorFlow JS
_TFJS allows the ordinary user to benefit from deep learning on his own computer_

### Privacy and Performance

Being able to delegate the machine learning process to each users using javascript has two main benefits

1. Privacy
2. Performance

### Creating and Training the Neural Network on the Fly

Creating a [Simple Convolutional Neural Network](https://github.com/ackRow/SlouchyJS/blob/250afbd17bb918288f64071a775f4531ba46040a/slouchy_js/neural_net.js#L24) at each javascript run.

The CNN is initialised randomly to then be [trained](https://github.com/ackRow/SlouchyJS/blob/250afbd17bb918288f64071a775f4531ba46040a/slouchy_js/neural_net.js#L74) using pictures from the user's webcam.

The training is done in a few seconds (MacBook i5) and is usually fairly accurate using 10 epochs : ~75%
[Hyperparameters](https://github.com/ackRow/SlouchyJS/blob/250afbd17bb918288f64071a775f4531ba46040a/slouchy_js/neural_net.js#L64) could be tuned to get better results.

__However it seems unlikely that this simple CNN will ever capture the complexity of the human posture and relies too much on other factors (lightning or background colour) so it will never generalize.__

## Transfer Learning using Python
_Python is still the preferred language for deep learning_

### Pre-Train Neural Network

SlouchyJS allows us to [download our training data and trained neural network](https://github.com/ackRow/SlouchyJS/blob/250afbd17bb918288f64071a775f4531ba46040a/slouchy_js/dev.js#L64).

We can then use our dataset to train heavier neural network using Python Tensorflow for better performance.

Finally we just have to [load the saved model in SlouchyJS](https://github.com/ackRow/SlouchyJS/blob/250afbd17bb918288f64071a775f4531ba46040a/slouchy_js/dev.js#L78)

### Transfer Learning

The most computation effective solution remains using transfer learning on existing pre-trained model especially object detection ones like [Yolo](https://pjreddie.com/darknet/yolo/)