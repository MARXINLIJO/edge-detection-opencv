# edge-detection-opencv

## Aim

To perform edge detection using Sobel, Roberts, Prewitt, Laplacian, and Canny edge detectors.

---

## Software Required

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

## ⚙️ Algorithm

### Step 1:
Import all the necessary modules for the program.

### Step 2:
Load an image using `cv2.imread()`.

### Step 3:
Convert the image to grayscale.

### Step 4:
Apply **Sobel operator** using OpenCV to detect edges.

### Step 5:
Apply **Prewitt operator** using custom kernels.

### Step 6:
Apply **Roberts operator** using custom kernels.

### Step 7:
Apply **Laplacian operator** using OpenCV.

### Step 8:
Apply **Canny edge detector** using OpenCV.

### Step 9:
Display all edge-detected images for comparison.

---
### Program
---

## Developed By

- **Name: Thajesh K**
- **Register No: 212223230229**

---
###  Sobel Edge Detector

```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image23.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Sobel operator
sobel_x = cv2.Sobel(img, cv2.CV_64F, 1, 0, ksize=3)
sobel_y = cv2.Sobel(img, cv2.CV_64F, 0, 1, ksize=3)

sobel = cv2.magnitude(sobel_x, sobel_y)
sobel = cv2.convertScaleAbs(sobel)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(sobel, cmap='gray')
plt.title("Sobel Edge Detection")
plt.axis('off')

plt.show()

```
###  Prewitt Edge Detector

```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('image23.jpg', cv2.IMREAD_GRAYSCALE)

# Prewitt kernels
kernel_x = np.array([[-1, 0, 1],
                     [-1, 0, 1],
                     [-1, 0, 1]])

kernel_y = np.array([[-1, -1, -1],
                     [ 0,  0,  0],
                     [ 1,  1,  1]])

prewitt_x = cv2.filter2D(img, cv2.CV_32F, kernel_x)
prewitt_y = cv2.filter2D(img, cv2.CV_32F, kernel_y)

prewitt = cv2.magnitude(prewitt_x, prewitt_y)
prewitt = cv2.convertScaleAbs(prewitt)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(prewitt, cmap='gray')
plt.title("Prewitt Edge Detection")
plt.axis('off')

plt.show()


```

###  Roberts Edge Detector
```

import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('image23.jpg', cv2.IMREAD_GRAYSCALE)

# Roberts kernels
kernel_x = np.array([[1, 0],
                     [0, -1]])

kernel_y = np.array([[0, 1],
                     [-1, 0]])

roberts_x = cv2.filter2D(img, cv2.CV_32F, kernel_x)
roberts_y = cv2.filter2D(img, cv2.CV_32F, kernel_y)

roberts = cv2.magnitude(roberts_x, roberts_y)
roberts = cv2.convertScaleAbs(roberts)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(roberts, cmap='gray')
plt.title("Roberts Edge Detection")
plt.axis('off')

plt.show()

```

###  Laplacian Edge Detector
```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image23.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Laplacian operator
laplacian = cv2.Laplacian(img, cv2.CV_64F)

laplacian = cv2.convertScaleAbs(laplacian)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(laplacian, cmap='gray')
plt.title("Laplacian Edge Detection")
plt.axis('off')

plt.show()



```

###  Canny Edge Detector

```

import cv2
import matplotlib.pyplot as plt

img = cv2.imread('image23.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Canny edge detector
canny = cv2.Canny(img, 100, 200)

plt.figure(figsize=(10, 5))

plt.subplot(1, 2, 1)
plt.imshow(img, cmap='gray')
plt.title("Original Image")
plt.axis('off')

plt.subplot(1, 2, 2)
plt.imshow(canny, cmap='gray')
plt.title("Canny Edge Detection")
plt.axis('off')

plt.show()


```


## Output

###  Sobel Edge Detector
- Detects edges in horizontal and vertical directions  
- Produces gradient-based edge map  

<img width="762" height="400" alt="image" src="https://github.com/user-attachments/assets/03c69c58-8254-41c0-807c-4cd699fe5ec8" />

###  Prewitt Edge Detector
- Similar to Sobel but simpler kernel  
- Detects directional edges  

<img width="740" height="390" alt="image" src="https://github.com/user-attachments/assets/947e239d-c28d-46aa-800f-560c5dc4e009" />



###  Roberts Edge Detector
- Detects edges using diagonal gradients  
- Sensitive to noise  
<img width="740" height="400" alt="image" src="https://github.com/user-attachments/assets/7759118f-cbfc-4486-9eae-cfc3887feb1b" />



###  Laplacian Edge Detector
- Detects edges using second-order derivatives  
- Highlights rapid intensity changes  
<img width="740" height="398" alt="image" src="https://github.com/user-attachments/assets/8c94473e-6d31-4571-a778-9865e0366cf0" />



###  Canny Edge Detector
- Multi-stage edge detection  
- Produces clean and thin edges  

<img width="745" height="402" alt="image" src="https://github.com/user-attachments/assets/2756e5fd-5bb7-4ec9-9fc5-a00c6936fa54" />

---

## Result

Thus, edges are successfully detected using Sobel, Prewitt, Roberts, Laplacian, and Canny edge detection techniques. Each method highlights edges differently based on gradient and intensity variations, improving feature extraction and analysis.
