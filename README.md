# Workshop 3 – Canny Edge Detection

## Aim
To implement the Canny Edge Detection algorithm using Python and OpenCV to identify and highlight edges in a sample image.
## Name: SANTHIYA B
## REGNO : 212224230247
## Objective
- To understand the concept of edge detection.
- To apply Gaussian Blur for noise reduction.
- To implement the Canny Edge Detection algorithm.
- To observe how different parameter settings affect the detected edges.

## Technologies Used
- Python
- OpenCV (cv2)
- NumPy
- Matplotlib
- Jupyter Notebook

## Algorithm
1. Import the required libraries.
2. Load the input image in grayscale.
3. Apply Gaussian Blur to reduce noise.
4. Apply the Canny Edge Detection algorithm.
5. Display the original grayscale image.
6. Display the detected edges.

## Python Code

```python
import cv2
import matplotlib.pyplot as plt

# Read image in grayscale
img = cv2.imread('abinayaaaa.jpg', cv2.IMREAD_GRAYSCALE)

# Apply Gaussian Blur
blurred = cv2.GaussianBlur(img, (5, 5), 0)

# Apply Canny Edge Detection
edges = cv2.Canny(blurred, 50, 150)

# Display output
plt.figure(figsize=(10, 5))

plt.subplot(121)
plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.axis('off')

plt.subplot(122)
plt.imshow(edges, cmap='gray')
plt.title('Detected Edges')
plt.axis('off')

plt.show()
```

## Output
<img width="950" height="556" alt="image" src="https://github.com/user-attachments/assets/76b32dc4-7ba3-46fc-ae27-f63bffb6772b" />




## Result
The Canny Edge Detection algorithm was successfully implemented using Python and OpenCV. The edges of the input image were detected and visualized, and the effect of different parameter settings was understood.
