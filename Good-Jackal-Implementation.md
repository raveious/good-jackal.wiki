# Basic objectives
* Use the PlayStation Eye camera for visual input
* Select an object for the Jackal to “play with”
* Develop a node to track the visual position of the object using OpenCV
* Develop a motion control model to follow the position of the ball.
* Include node launching from the PlayStation controller

## Headless Ball Tracking
This node has no GUI elements and can be run on a laptop or the Jackal. The first thing it does is try to read filtering parameters from the parameter server, if the parameters don't exist then it will set default values and write them to the parameter server. It subscribes to the usb camera image topic, when an image is received, it does the following steps:
1. Read image as BGR8 encoding
2. Convert to HSV colorspace
3. Blur the hsv image to fuzz edges
4. Apply the HSV threshold to the blurred image
5. Erode the thresholded image
6. Dialate the eroded image
7. Apply a small blur to blend edges of dialated image
8. Find the largest area contour, we assume this is the ball
9. If the ball has a radius larger than 20 pixels, and is below the top 90 pixels, publish the location of the ball, otherwise publish null message

Notes:
*  Required for operation is OpenCV 2.4.8, but may work with other versions (untested).

### Calibration
This node goes through all the same steps as the headless tracker, but will display the image at each step of the filtering. It also provides trackbars to adjust the filtering on the fly. The trackbars do not change the headless node parameters, you need to copy your values found with the calibration into the headless_tracker program. However, if the headless_tracker is running then it will display the ball location on the results screen of the calibration.

![calibration window](https://github.com/raveious/good-jackal/raw/master/images/ball_lock.png)

## Turning recognition into tracking

### Theory
Our motion control implements a simple Proportional-Integral controller to track the ball.There are separate controllers for turning and speed calculations. The turning controller only evaluates the X position of the ball, seen by the tracking algorithm. The speed controller only evaluates the distance of the ball.

### Motion Control
The distance calculation is a interpolated value based on calibration values using the pixel size of the ball at a predetermined distance. The distance control tries to hold a constant value of 1.5 meters from the ball. In order to keep the Jackal safe, it will ignore reads from the ball if it is too small. Meaning that is ignores the ball if it is too far away.

## Potential Improvements
* Research into other control schemes which do not rely on constant delay or dead time delays
* Potential alternative is a Smith Predictor if some issues can be resolved
* Switch to a lower camera resolution to increase throughput from camera to motion control
* Determine heading to the ball and use controller to match heading against the IMU localization

