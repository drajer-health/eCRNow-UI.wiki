# Welcome to the eCRNow-UI Wiki

This wiki serves as a comprehensive guide for developers, contributors, and users of the **eCRNow-UI** project. Here, you'll find detailed instructions, best practices, and resources to help you build, configure, and run the application successfully.

---

## Overview

**eCRNow-UI** is a React-based application that serves as the frontend for the eCRNow solution. The application is designed to streamline electronic case reporting and integrate seamlessly with the eCRNow backend services.

---

## Quick Links

- **[[Pre-Requisites](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#pre-requisites)](#pre-requisites)**  
  Key tools and technologies required to set up the application.  
- **[[Steps to Build and Run the App](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#steps-to-build-and-run-the-app)](#steps-to-build-and-run-the-app)**  
  Instructions for cloning, installing, and running the application locally.  
- **[[Configuration Details](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#configuration-details)](#configuration-details)**  
  Information on required environment variables and additional configurations.  
- **[[Deployment Guide](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#deployment-guide)](#deployment-guide)** *(Coming Soon)*  
  Steps for deploying the application to a production environment or web server.  
- **[[Feature Documentation](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#feature-documentation)](#feature-documentation)** *(Coming Soon)*  
  A detailed guide on the application's core features and their functionality.  
- **[[Troubleshooting & FAQ](https://chatgpt.com/c/67933813-da94-8011-87a6-a97ddca71775#troubleshooting-faq)](#troubleshooting-faq)** *(Coming Soon)*  
  Solutions to common issues and frequently asked questions.  

---

## Pre-Requisites

Before setting up the application, ensure you have the following installed on your machine:

- **NodeJS 12.4.1 or above**  
- **Git**  

---

## Steps to Build and Run the App

### Clone the Repository

```bash
git clone https://github.com/drajer-health/eCRNow-UI.git
```

### Build and Run the Application

1. Navigate to the project directory:
   ```bash
   cd eCRNow-UI
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the application in development mode:
   ```bash
   npm start
   ```
   - Open [http://localhost:3000/](http://localhost:3000) in your browser to view the app.
   - The page will reload automatically if you make edits, and lint errors will be displayed in the console.

---

## Configuration Details

### Environment File: `.env`

Update the following key in the `.env` file to point to your eCRNow backend service:

```env
REACT_APP_ECR_BASE_URL=<backend_service_base_url>
```

### Additional Configurations

For production deployment or hosting on a Tomcat web server, refer to the detailed instructions in the file: **`Steps to Run eCRNow-UI.docx`**.

---

## Placeholders for Upcoming Pages

- **Deployment Guide**: How to build and deploy the application in a production environment.  
- **Feature Documentation**: A detailed guide to the key features of eCRNow-UI.  
- **Troubleshooting & FAQ**: Solutions to common setup and runtime issues.  

