# EcoMind continuous integration and deployment

The next image presents the EcoMind continous integration and deployment.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/9357b179-6c7b-43e8-a060-a4bcb3602726)

Following, each element of the previous image is described.

## EcoMind continuous integration

**Continuous Integration** (CI) is a software development practice that involves regularly integrating code changes into a shared repository. The primary goal of CI is to automate the process of building, testing, and validating code changes to ensure that they integrate smoothly and work together cohesively.

The EcoMind continuous integration process is presented in the previous image. This process is contained from step 1 to 4 as explained next:
* **Step 1 (manual):** The process starts when the developer codifies new changes or functionalities to the EcoMind application, and pushes those changes to EcoMind Github repository (https://github.com/SASVAR-Project/Ecomind/).
* **Step 2 (automated):** GitHub takes those changes and updates the repository `main` branch with the new changes.
* **Step 3 (automated):** Once there are changes in the main branch, GitHub triggers some workflows.
  * **Step 3.1 (automated):** A workflow called `Linter` is executed. This workflows checkouts the code, install a dependency called `flake8` (a popular Python tool used for code linting and style enforcement), and executes flake8 to analyze the Python code for potential errors, adherence to coding conventions, and style issues. If there is a failure, the CI process ends here. The code of this workflow can be found [here](https://github.com/SASVAR-Project/Ecomind/blob/main/.github/workflows/linter.yml).
  * **Step 3.2 (automated):** A workflow called `Uni Tests` is executed. This workflows checkouts the code, install a set of dependencies, and executes a set of unit tests to verify the correctness of individual units or components of the EcoMind code. If there is a failure, the CI process ends here. The code of this workflow can be found [here](https://github.com/SASVAR-Project/Ecomind/blob/main/.github/workflows/unit_test.yml).
  * **Step 3.3 (automated):** A workflow called `Docker Image CI` is executed. This workflows checkouts the code, connects to a DockerHub account, builds a new Docker image and pushes that image to a DockerHub repository. DockerHub serves as a central repository for Docker images. The code of this workflow can be found [here](https://github.com/SASVAR-Project/Ecomind/blob/main/.github/workflows/docker_image.yml).
* **Step 4 (automated):** DockerHub takes those image changes and updates the repository with the new changes.

## EcoMind deployment

The EcoMind deployment process is presented in the previous image. This process represents the step 5 as explained next:
* **Step 5 (manual):** Once a new DockerHub image is created, the EcoMind developers connects to the EcoMind server (which requires to have Docker installed), and removes the old EcoMind container, and creates a new container based on the updated DockerHub image. 

After Step 5 is executed, users can access to the latest EcoMind version from their own browsers.