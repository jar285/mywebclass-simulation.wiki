### Prerequisites

Please ensure that you have the required software installed on your computer before proceeding:

- GitHub: a code hosting platform for version control and collaboration
- Git: a version control system
- PyCharm: an integrated development environment (IDE) for writing and running Python code
- Node.js: a JavaScript runtime that includes npm, a package manager for installing dependencies and running Playwright Test

### Installation and Local Setup

To install and run the MyWebClass-simulation project, please follow these steps:

1. Clone the project repository from GitHub using the SSH link provided. 
2. Open a terminal window and enter the following command:

``git clone git@github.com:jar285/mywebclass-simulation.git``

3. Open PyCharm and create a new project from the cloned repository. 
4. Choose "Get from VCS" in the welcome screen and paste the SSH link. Then, click "Clone".

5. Install npm dependencies by opening a terminal window in PyCharm (View > Tool Windows > Terminal) and typing the following command:

``npm install``

6. Start the local server by typing the following command:

``npm start``

7. Install Playwright by typing the following command:

``npx install playwright``

8. To record a Playwright test, start a Chromium window by typing the following command:

``npx playwright codegen localhost:3000``

9. Enable GitHub Pages in your repository settings:
  * Go to the repository's settings page on GitHub (https://github.com/jar285/mywebclass-simulation/settings).
  * Scroll down to the "GitHub Pages" section.
  * Under Build and Deployment, set the Source to GitHub Actions.

10. Create a .github/workflows directory in your project's root directory, if it doesn't already exist, by running the following command in your terminal:

``mkdir -p .github/workflows``

11. Create a new YAML file in the workflows directory called "deploy.yml" and paste the following code:


    ``name: Deploy to GitHub Pages``
       on:
     
    push:
    
    branches:
      - main

    jobs:
       build-and-deploy:
         runs-on: ubuntu-latest

    steps:
    - name: Checkout repository
      uses: actions/checkout@v2

    - name: Set up Node.js
      uses: actions/setup-node@v2
      with:
        node-version: 14

    - name: Install dependencies
      run: npm ci

    - name: Build the project
      run: npm run build

    - name: Deploy to GitHub Pages
      uses: peaceiris/actions-gh-pages@v3
      with:
        github_token: ${{ secrets.GITHUB_TOKEN }}
        publish_dir: ./dist``

12. Commit and push the changes to GitHub by running the following commands in your terminal:

``git add .github/workflows/deploy.yml``

``git commit -m "Add GitHub Actions workflow for deploying to GitHub Pages"``

``git push``

13. Return the GitHub workflow under Actions to deploy the website.
