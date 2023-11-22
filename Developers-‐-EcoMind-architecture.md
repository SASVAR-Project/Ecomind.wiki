# EcoMind architecture

The next image presents the EcoMind architecture.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/3d15b678-4ab9-4b47-8b2c-db1e71d9e732)

Following, each element of the previous image is described.

## General information

EcoMind is a web application developed with the next stack of technologies:
* **Django/Python:** EcoMind project is based in the Django 4.0 framework. Django is a high-level Python web framework that simplifies and speeds up the development of web applications.
* **DTL, HTML, CSS, JavaScript:** EcoMind graphical user interfaces use Django Template Language (DTL) as its base. DTL help developers build dynamic web pages. These dynamic web pages are also constructed by using HTML, CSS and JavaScript.
* **SQLite:** EcoMind information is stored inside SQLite database. SQLite is a relational database management system (RDBMS). It is a lightweight and efficient database engine that operates without a separate server process.
* **Docker:** The EcoMind project is containerized with the use of Docker. Docker is a popular platform used for building, shipping, and running applications within containers. The use of Docker is described in this page.

## Server

The EcoMind project is deployed in a server. The EcoMind project contains an Model-View-Template (MVT) architecture as explained following:
* **Models:** The `Model` layer contains the application data. Here classes such as `CustomUser`, `Product`, `Tag`, and `Activity`, among others, are defined. This layer encapsulates the data and defines how it's manipulated and accessed. Therefore, the `Model` layer connects with the SQLite database to store and retrieve information when needed.
* **Templates:** The `Template` layer is responsible for rendering the user interface. It's where HTML, along with Django Template Language (DTL), is used to structure and display the data. Several templates are created to represent the different EcoMind sections, such as `home.html`, `store. html`, and `classify.html`, among others.
