# Prerequisites
Please ensure that you have the required software installed on your computer before proceeding:

* GitHub: a code hosting platform for version control and collaboration
* Git: a version control system
* PyCharm: an integrated development environment (IDE) for writing and running Python code
* Node.js: a JavaScript runtime that includes npm, a package manager for installing dependencies and running Playwright Test.

# Installation

To install and run the MyWebClass-simulation project, please follow these steps:

### Clone the project repository from GitHub using the SSH link provided.
![image](https://user-images.githubusercontent.com/114028249/227365550-70ebe6ab-aedc-46d2-90e6-83b915e6b9d9.png)

### Open PyCharm and create a new project from the cloned repository by clicking on "Get from VCS", pasting the SSH link, and cloning the repository.
![image](https://user-images.githubusercontent.com/114028249/227365208-c4705573-5965-44cf-ba74-c56160d264a4.png)
![image](https://user-images.githubusercontent.com/114028249/227365677-d9a69c84-ff28-4d20-aa3d-f807c780a4b9.png)


### Install Node Dependencies and Run
Open the Terminal from the bottom menu. Enter the commands:
- npm install
- npm start
1. This will start the local server and open the project in your default browser at http://localhost:3000/.
2. Install Playwright by typing the following command: npx install playwright.
3. To record a Playwright test, start a Chromium window by typing the following command: npx playwright codegen localhost:3000.


