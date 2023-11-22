# EcoMind manual

This page describes how to use the EcoMind application. The entire process is split into four main activities: (1) Account creation or login, (2) Tagging, (3) Classification, (4) Check my activity, (5) Check my points, and (6) Purchase virtual products.

## 1) Account creation or login

### Account creation 

If you are a new EcoMind user, the first step is to create an account in the `/register` route. There, you should complete your name and password (as shown in the next figure). That information will be used later for you login.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/e0188d5d-6d09-4680-96bd-a2996875ba83)

### Login 

If you are a recurring EcoMind user, the first step is to connect to the application in the `/login` route (as shown in the next figure).

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/6b640542-7770-4f50-b2b6-08392761c3f9)

## 2) Tagging

Once logged, the user can start to tag images in the `/create_tag` route. We suggest that the user stores the images in a local folder. The images should be stored as a combination of the username and the image title using PascalCase. For example: `MariaWaterBottle.jpg`. Then, the user should follow the next process to tag an image (refer to the next image):

* **1)** The user should upload a specific image.
* **2)** The user should select the previous image. It should appear the name of the image followed by "- Observación". For example: `MariaWaterBottle - Observación`. If this doesn't appear, the user should use another image. You can use the next sample images in this [link](https://github.com/SASVAR-Project/Ecomind/tree/main/docs/test_images).
* **3)** The user should select the corresponding values to the corresponding classification categories based on the uploaded image. You can refer the tagging guide in this [link](https://github.com/SASVAR-Project/Ecomind/blob/main/docs/guia_de_etiquetado.pdf).
* **4)** Finally, the user should click "Etiquetar residuo".

If the tagging process is success, some points will be added to that user.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/9ce1b27b-f35d-4b16-acc9-3672d0603515)

