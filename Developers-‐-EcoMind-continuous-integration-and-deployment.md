# EcoMind continuous integration and deployment

The next image presents the EcoMind continous integration and deployment.

![image](https://github.com/SASVAR-Project/Ecomind/assets/2061370/2be306b2-bf92-49e1-9a12-b41e76ac8b95)

Following, each element of the previous image is described.

## EcoMind continuous integration

**Continuous Integration** (CI) is a software development practice that involves regularly integrating code changes into a shared repository. The primary goal of CI is to automate the process of building, testing, and validating code changes to ensure that they integrate smoothly and work together cohesively.

The EcoMind continuous integration process is presented in the previous image. This process is contained from step 1 to 5 as explained next:
* **Step 1 (manual):** The process starts when the developer codifies new changes or functionalities to the EcoMind application, and pushes those changes to EcoMind Github repository (https://github.com/SASVAR-Project/Ecomind/).
* **Step 2 (automated):** GitHub (a web-based platform used for version control and collaboration, focused on hosting and managing Git repositories) takes those changes and update the repository `main` branch with the new changes.
* **Step 3 (automated):** Once there are changes in the main branch, GitHub triggers some workflows.
  * **Step 3.1 (automated):** A workflow called Linter is executed. This workflows checkouts the code, install a dependency called flake8 (a popular Python tool used for code linting and style enforcement), and executes flake8 to analyze the Python code for potential errors, adherence to coding conventions, and style issues. The code of this workflow can be found [here](https://github.com/SASVAR-Project/Ecomind/blob/main/.github/workflows/linter.yml).
