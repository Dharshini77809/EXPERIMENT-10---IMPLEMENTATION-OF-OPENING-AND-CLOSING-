## IMPLEMENTATION-OF-OPENING-AND-CLOSING
### Aim
To write a Python program using OpenCV to perform morphological Opening and Closing operations on an image.

The program performs the following operations:
Morphological Opening Morphological Closing Software Used Anaconda – Python 3.7 Jupyter Notebook / VS Code OpenCV (cv2) NumPy Matplotlib

### Algorithm
  Step 1:
Import the required libraries: OpenCV, NumPy, and Matplotlib.

  Step 2:
Create or load an input image containing foreground objects.

  Step 3:
Display the original image.

  Step 4:
Create a structuring element (kernel) of suitable size.

  Step 5: Opening Operation
Apply the Opening operation using the structuring element. Opening consists of Erosion followed by Dilation. Remove small foreground noises while preserving the shape of larger objects. Display the opened image.

  Step 6: Closing Operation
Apply the Closing operation using the structuring element. Closing consists of Dilation followed by Erosion. Fill small holes and gaps within foreground objects. Display the closed image.

  Step 7:
Compare the original, opened, and closed images.

## Program

  ### Name: PRIYADHARSHINI S
  ### Register No: 212225230218
  
```python 
import numpy as np
import cv2
import matplotlib.pyplot as plt
blank=np.zeros((600,600))
import numpy as np
import matplotlib.pyplot as plt

image = np.zeros((600, 600, 3), dtype=np.uint8)

plt.imshow(image)
plt.axis('on')
plt.show()
def load_image():
    blank_image = np.zeros((600, 600), dtype=np.uint8)
    font = cv2.FONT_HERSHEY_SIMPLEX

    cv2.putText(
        blank_image,
        text='PRIYA',
        org=(50, 300),
        fontFace=font,
        fontScale=5,
        color=(255, 255, 255),
        thickness=25,
        lineType=cv2.LINE_AA
    )
    return blank_image


def display_img(img):
    fig = plt.figure(figsize=(12, 10))
    ax = fig.add_subplot(111)
    ax.imshow(img, cmap='gray')
    plt.show()


img = load_image()
display_img(img)
kernel=np.ones((5,5),dtype=np.uint8)
white_noise=np.random.randint(low=0,high=2,size=(600,600))
white_noise = white_noise*255
noise_img = white_noise+img
display_img(noise_img)
print(noise_img.dtype)
noise_img = noise_img.astype(np.uint8)
opening = cv2.morphologyEx(noise_img, cv2.MORPH_OPEN, kernel)
display_img(opening)
black_noise = np.random.randint(low=0,high=2,size=(600,600))
black_noise= black_noise * -255
black_noise_img = img + black_noise
black_noise_img[black_noise_img==-255] = 0
display_img(black_noise_img)
black_noise_img = black_noise_img.astype(np.uint8)

closing = cv2.morphologyEx(
    black_noise_img,
    cv2.MORPH_CLOSE,
    kernel
)

display_img(closing)
display_img(img)
gradient = cv2.morphologyEx(img,cv2.MORPH_GRADIENT,kernel)
display_img(gradient)
```
### OUTPUT
<img width="493" height="481" alt="Screenshot 2026-12-03 123144" src="https://github.com/user-attachments/assets/53d2a68d-4037-4a95-add1-41b8a8441491" />
<img width="565" height="522" alt="Screenshot 2026-12-03 123317" src="https://github.com/user-attachments/assets/e323ee0b-4ba3-4e17-8b18-c84d42c68114" />
<img width="575" height="522" alt="Screenshot 2026-12-03 123326" src="https://github.com/user-attachments/assets/916650a6-c90c-4a57-b3e0-ebb362b85a96" />
<img width="580" height="526" alt="Screenshot 2026-12-03 123337" src="https://github.com/user-attachments/assets/4399d6c4-eb08-47ed-adc8-946d16dbf0b6" />
<img width="577" height="517" alt="Screenshot 2026-12-03 123344" src="https://github.com/user-attachments/assets/a1898413-cfc1-4ee9-8383-99d9bf333f9a" />
<img width="576" height="515" alt="Screenshot 2026-12-03 123351" src="https://github.com/user-attachments/assets/2fcdae70-95d0-4a1d-a85c-1de78973d662" />
<img width="565" height="510" alt="Screenshot 2026-12-03 123400" src="https://github.com/user-attachments/assets/accdacc9-245f-4e0a-bf09-0225530c5f83" />
<img width="555" height="506" alt="Screenshot 2026-12-03 123408" src="https://github.com/user-attachments/assets/abc12dcc-ade3-4d8f-9965-d82a64c6a28a" />

 ## RESULT
   Thus, the morphological operations Opening and Closing are successfully implemented using OpenCV.




