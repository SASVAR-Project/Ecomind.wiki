# EcoMind architecture

The next image presents the EcoMind architecture.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/3d15b678-4ab9-4b47-8b2c-db1e71d9e732)

Following, each element of the previous image is described.

## General information

EcoMind is a web application developed with the next stack of technologies:
* **Django/Python:** EcoMind project is based in the Django 4.0 framework. Django is a high-level Python web framework that simplifies and speeds up the development of web applications.
* **DTL, HTML, CSS, JavaScript:** EcoMind graphical user interfaces use Django Template Language (DTL) as its base. DTL help developers build dynamic web pages. These dynamic web pages are also constructed by using HTML, CSS and JavaScript.
* **SQLite:** EcoMind information is stored inside SQLite database. SQLite is a relational database management system (RDBMS). It is a lightweight and efficient database engine that operates without a separate server process.
* **Docker:** The EcoMind project is containerized with the use of Docker. Docker is a popular platform used for building, shipping, and running applications within containers. The use of Docker is described in this [link](https://github.com/SASVAR-Project/Ecomind/wiki/Developers-‐-EcoMind-continuous-integration-and-deployment).

## Server

The EcoMind project is deployed in a server. The EcoMind project contains two important folders at its root: (i) `EcoMind` and (ii) `web_app`.

### EcoMind folder

The `EcoMind` folder contains critical information about the project, such as settings and urls. The `urls.py` file serves as a mapping mechanism that directs incoming HTTP requests (from the final users) to the appropriate `views` or other parts of the application that will respond to those requests.

### web_app folder

The `web_app` is the main `EcoMind` Django application. It contains all the critical logic of the system. This application defines an Model-View-Template (MVT) architecture as explained following:
* **Models:** The `Model` layer contains the application data. Here classes such as `CustomUser`, `Product`, `Tag`, and `Activity`, among others, are defined. This layer encapsulates the data and defines how it's manipulated and accessed. Therefore, the `Model` layer connects with the SQLite database to store and retrieve information when needed.
* **Templates:** The `Template` layer is responsible for rendering the user interface. It's where HTML, along with Django Template Language (DTL), is used to structure and display the data. Several templates are created to represent the different EcoMind sections, such as `home.html`, `store. html`, and `classify.html`, among others.
* **Views:** The `View` layer handles the logic that processes client requests, connects with models, and passes the data to the templates to be presented to the final user. It acts as an intermediary between the Model and the Template layers. There are several EcoMind views functions to handle all this logic, such as `login`, `register`, and `create_tag`, among others.

## Client

It represents the users of the EcoMind application. Those users connects to the EcoMind application by using desktop browsers, the HTTP protocol and the application URL. The entry point is the `EcoMind/urls.py` file that directs incoming HTTP requests to the proper parts of the application, and generates proper responses to the users.
