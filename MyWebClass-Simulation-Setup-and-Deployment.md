# Clone the project repository from GitHub using the SSH link provided. 
# Open a terminal window and enter the following command:
git clone git@github.com:jar285/mywebclass-simulation.git

# Open PyCharm and create a new project from the cloned repository. 
# Choose "Get from VCS" in the welcome screen and paste the SSH link. 
# Then, click "Clone".

# Install npm dependencies by opening a terminal window in PyCharm 
# (View > Tool Windows > Terminal) and typing the following command:
npm install

# Start the local server by typing the following command:
npm start

# Install Playwright by typing the following command:
npx install playwright

# To record a Playwright test, start a Chromium window by typing the following command:
npx playwright codegen localhost:3000

# Enable GitHub Pages in your repository settings:
# 1. Go to the repository's settings page on GitHub (https://github.com/jar285/mywebclass-simulation/settings).
# 2. Scroll down to the "GitHub Pages" section.
# 3. Under Build and Deployment, set the Source to GitHub Actions.

# Create a .github/workflows directory in your project's root directory, 
# if it doesn't already exist, by running the following command in your terminal:
mkdir -p .github/workflows

# Create a new YAML file in the workflows directory called "deploy.yml" 
# and paste the following code:
name: Deploy to GitHub Pages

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
        publish_dir: ./dist

# Commit and push the changes to GitHub by running the following commands in your terminal:
git add .github/workflows/deploy.yml
git commit -m "Add GitHub Actions workflow for deploying to GitHub Pages"
git push

# Rerun the GitHub workflow under Actions to deploy the website.
