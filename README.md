## OPENING--AND-CLOSING

### Name : VENKATESH.P
### Reg No : 212225230295

## Aim
To implement Opening and Closing using Python and OpenCV.

## Software Required
1. Anaconda - Python 3.7
2. OpenCV
## Algorithm:
### Step1:
Import the necessary packages


### Step2:
Create the Text using cv2.putText

### Step3:
Create the structuring element

### Step4:
Use Opening operation

### Step5:
Use Closing Operation
 
## Program:
```

# Import the necessary packages
import cv2
import numpy as np
import matplotlib.pyplot as plt

# Create a blank black image
image = np.zeros((500, 500, 3), dtype=np.uint8)

# Add text on the image
font = cv2.FONT_HERSHEY_SIMPLEX
cv2.putText(
    image,
    'VENKATESH',
    (100, 250),
    font,
    1,
    (255, 255, 255),
    2,
    cv2.LINE_AA
)

# Create the structuring element (kernel)
kernel = np.ones((3, 3), np.uint8)

# Opening: Erosion followed by Dilation
opened_image = cv2.morphologyEx(
    image,
    cv2.MORPH_OPEN,
    kernel
)

# Closing: Dilation followed by Erosion
closed_image = cv2.morphologyEx(
    image,
    cv2.MORPH_CLOSE,
    kernel
)

# Display all three images side by side
plt.figure(figsize=(15, 5))

# Display input image
plt.subplot(1, 3, 1)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))
plt.title("Input Image with Text")
plt.axis('off')

# Display opening operation
plt.subplot(1, 3, 2)
plt.imshow(cv2.cvtColor(opened_image, cv2.COLOR_BGR2RGB))
plt.title("Opening Operation")
plt.axis('off')

# Display closing operation
plt.subplot(1, 3, 3)
plt.imshow(cv2.cvtColor(closed_image, cv2.COLOR_BGR2RGB))
plt.title("Closing Operation")
plt.axis('off')

# Adjust spacing and display
plt.tight_layout()
plt.show()
```
## Output:

### Display the input Image
![alt text](image.png)

### Display the result of Opening
![alt text](image-1.png)


### Display the result of Closing
![alt text](image-2.png)

## Result
Thus the Opening and Closing operation is used in the image using python and OpenCV.
