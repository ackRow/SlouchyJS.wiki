_Webcam pictures are key to classify the user's posture_
## Usual Webcam Set Up
1. Class constructor
``` javascript
// webcam.js
class WebCam {
  constructor(videoElmt, canvas) {
    this.videoElmt = videoElmt; // html video tag
    this.canvas = canvas; // hidden canvas
    this.hasWebcamAccess = false;
  }
...
```
2. Stream from the webcam
``` javascript
// webcam.js
getMediaStream() {
    navigator.getUserMedia = ( navigator.getUserMedia ||
                     navigator.webkitGetUserMedia ||
                     navigator.mozGetUserMedia ||
                     navigator.msGetUserMedia);

    return window.navigator.mediaDevices.getUserMedia({video: true}).then(mediaStream => ...
```
3. Taking picture
``` javascript
// webcam.js
takePicture(img_size) {
    return this.imageCapture.grabFrame().then(imageBitmap => ...
```
We need to convert the [ImageBitmap](https://developer.mozilla.org/en-US/docs/Web/API/ImageBitmap) to a matrix of pixels to then use `tensorflow`

4. Conversion (tricky way)
The simple way I found was to use a canvas
``` javascript
// webcam.js
ctx.drawImage(imageBitmap, 0,0, img_size, img_size);
let x = [];

for(let i = 0; i < img_size; i++){
 x[i] = [];
 for(let j = 0; j < img_size; j++){
   let pixel = ctx.getImageData(j,i,1,1).data;

   // rgb is inverted for Keras pre trained model ?
   x[i][j] = [pixel[2]/255.0, pixel[1]/255.0, pixel[0]/255.0];
 }
}
return x;
```
It works fine but it require a hidden canvas on the html page

## the Tensorflow way
Inspired by [tfjs-example](https://github.com/tensorflow/tfjs-examples/blob/master/webcam-transfer-learning/webcam.js)

* Capturing images
``` javascript
capture() {
    return tf.tidy(() => {
      // Reads the image as a Tensor from the webcam <video> element.
      const webcamImage = tf.fromPixels(this.webcamElement);

      // Crop the image so we're using the center square of the rectangular
      // webcam.
      const croppedImage = this.cropImage(webcamImage);

      // Expand the outer most dimension so we have a batch size of 1.
      const batchedImage = croppedImage.expandDims(0);

      // Normalize the image between -1 and 1. The image comes in between 0-255,
      // so we divide by 127 and subtract 1.
      return batchedImage.toFloat().div(tf.scalar(127)).sub(tf.scalar(1));
    });
}
```