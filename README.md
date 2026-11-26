# DIPT-Ex-5
# image-enhancement-filters-opencv-5

## Aim

To write a Python program using OpenCV to apply different smoothing filters (Averaging, Weighted Averaging, Gaussian, Median) and sharpening filters (Laplacian Kernel and Laplacian Operator) for image enhancement, and display each result separately along with the original image for comparison.

---

## The program performs the following operations:

- Read and display an input image  
- Apply Averaging filter  
- Apply Weighted Averaging filter  
- Apply Gaussian filter  
- Apply Median filter  
- Apply Laplacian sharpening using kernel  
- Apply Laplacian operator  
- Display all outputs for comparison  

---

##  Software Used

- Anaconda – Python 3.7  
- Jupyter Notebook / VS Code  
- OpenCV (cv2)  
- NumPy  
- Matplotlib  

---

##  Algorithm

### Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:
Read the input image (e.g., `image.jpg`).

### Step 3:
Convert the image from BGR to RGB format for display.

### Step 4:
Apply Averaging Filter using `cv2.blur()`.

### Step 5:
Apply Weighted Averaging Filter using a custom kernel with `cv2.filter2D()`.

### Step 6:
Apply Gaussian Filter using `cv2.GaussianBlur()`.

### Step 7:
Apply Median Filter using `cv2.medianBlur()`.

### Step 8:
Apply Laplacian Sharpening using Kernel with `cv2.filter2D()`.

### Step 9:
Convert image to grayscale and apply Laplacian Operator using `cv2.Laplacian()`.

### Step 10:
Display all filtered images using a grid layout for comparison.

---

##  Developed By

- **Name:** Nishma sherin .K
- **Register No:** 212224240104

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
img = cv2.imread("lavander.jpg")
img = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
plt.imshow(img)
plt.title("Original Image")
plt.axis("off")
plt.show()
```
1.Averaging Filter:
```
avg = cv2.blur(img, (5,5))
plt.imshow(avg)
plt.title("Averaging Filter")
plt.axis("off")
plt.show()
```
2.Weighted Averaging Filter:
```
kernel = np.array([[1,2,1],
                 [2,4,2],
                 [1,2,1]], np.float32) / 16
weighted = cv2.filter2D(img, -1, kernel)
plt.imshow(weighted)
plt.title("Weighted Averaging Filter")
plt.axis("off")
plt.show()
```
3.Gaussian Filter:
```
gaussian = cv2.GaussianBlur(img, (5,5), 0)
plt.imshow(gaussian)
plt.title("Gaussian Filter")
plt.axis("off")
plt.show()
```
4.Median Filter:
```
median = cv2.medianBlur(img, 5)
plt.imshow(median)
plt.title("Median Filter")
plt.axis("off")
plt.show()
```
5.Laplacian Sharpening (Kernel):
```
kernel = np.array([[0,-1,0],
                   [-1,5,-1],
                   [0,-1,0]])
sharp = cv2.filter2D(img, -1, kernel)
plt.imshow(sharp)
plt.title("Laplacian Kernel")
plt.axis("off")
plt.show()
```
6.Laplacian Operator
```
lap = cv2.Laplacian(img, cv2.CV_64F)
lap = np.uint8(np.absolute(lap))
plt.imshow(lap)
plt.title("Laplacian Operator")
plt.axis("off")
plt.show()
```
---

##  Output

### original image:

<img width="538" height="607" alt="image" src="https://github.com/user-attachments/assets/2b5358f7-c71d-48fc-83bb-963814f910cb" />



### Averaging filter:

<img width="550" height="619" alt="image" src="https://github.com/user-attachments/assets/7e139808-71df-46c0-a69a-a69b12f5d15b" />


### weighted Averaging filter:

<img width="511" height="625" alt="image" src="https://github.com/user-attachments/assets/ce8436d9-36a6-4253-b4b9-8036382fcd83" />


### Gaussian filter:


<img width="538" height="618" alt="image" src="https://github.com/user-attachments/assets/c75827ea-be07-40e8-affd-ca9f683668e8" />


### Media filter:

<img width="607" height="624" alt="image" src="https://github.com/user-attachments/assets/59c69e8c-194b-40f5-a61e-b1686b4dcee6" />


### laplacian kernel:


<img width="577" height="609" alt="image" src="https://github.com/user-attachments/assets/e4e1459c-c2d6-49a2-9e8b-e061889f4f58" />


### laplacian operator:

<img width="290" height="306" alt="image" src="https://github.com/user-attachments/assets/bd534092-c0a4-45cf-bdda-505129421132" />


---

##  Result

Thus, smoothing filters and sharpening filters are successfully implemented using OpenCV.

The smoothing filters reduce noise and improve image quality, while sharpening filters enhance edges and details for better feature extraction.
