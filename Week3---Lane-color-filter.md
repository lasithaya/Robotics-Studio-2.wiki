### Lane color filter

Now let's filter out the lane line based on its color from the converted HSV image.

create a new `example4_blue_filter.py` file in `\node`s folder and modify the process_image function to the following and create a new `blue_filter' function to process the image

```python
def process_image(msg):
    try:
       # convert sensor_msgs/Image to OpenCV Image
        bridge = CvBridge()
        orig = bridge.imgmsg_to_cv2(msg, "bgr8")
        filtered=blue_filter(orig)
    except Exception as err:
        print err
    # show results
    show_image(filtered)
    
def blue_filter(img):
    hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
    lower_blue = np.array([60, 40, 40])
    upper_blue = np.array([150, 255, 255])
    mask = cv2.inRange(hsv, lower_blue, upper_blue)
    return mask
```

