# EcoMind manual

This page describes how to use the EcoMind application. The entire process is split into six main processes: (1) Account creation or login, (2) Tagging, (3) Classification, (4) Check my activity, (5) Check my points, and (6) Purchase virtual products.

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

If the tagging process is successful, some points will be added to that user.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/9ce1b27b-f35d-4b16-acc9-3672d0603515)

## 3) Classification

### Classification by tag

Once a tag is created, the user can carry out a classification process in the `/clasify_by_tag` route. The steps are simple (refer to the next image):

* **1)** The user should select a previously created tag.
* **2)** Finally, the user should click "Clasificar residuo".

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/d30d3cdf-4825-4c87-966d-64a9c301eb8e)

If the classification process is successful, it will show in which specific bin that product should be disposed, therefore, some points will be added to that user.

### Classification by form

Alternatively, the user can carry out a manual classification process in the `/clasify_by_form` route. The steps are simple (refer to the next image):

* **1)** The user should complete the form by selecting the respective values that applies to a specific waste.
* **2)** Finally, the user should click "Clasificar residuo".

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/888a06c9-a67d-4d05-8fba-6e63af117f96)

## 4) Check my activity

The user is able to track its activity across the EcoMind application, in the `/my_activity` route. The next image shows an example of a user who has tagged two image and classified one of them.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/66b0a7cf-1deb-4a64-a210-5c867b2a0053)

## 5) Check my points

The user is able to track its points history in the `/my_points` route. The next image shows an example of a user who has obtained 10 points in EcoMind.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/982bbc61-3d51-4daa-a6fd-2131b1622011)

## 6) Purchase virtual products

Once the users collects points, the user is able to purchase virtual products in the `/store` route. The next image shows an example of the store section.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/573ac5e2-cf29-46f6-83e4-86833d80ddf0)