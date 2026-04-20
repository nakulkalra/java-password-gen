# Project Setup Guide (Windows)

This document provides the necessary steps to set up Java and Maven on a Windows machine to run this project smoothly.

## 1. Install Java (JDK)
Maven requires Java to be installed to run. You can install any JDK version (version 11 or higher is recommended).
- Once installed, you must add the `JAVA_HOME` environment variable.

### Setting `JAVA_HOME`
1. Open the Start Search, type in **"Env"**, and choose **"Edit the system environment variables"**.
2. Click the **"Environment Variables..."** button.
3. Under System Variables, click **"New"**.
4. Variable name: `JAVA_HOME`
5. Variable value: `C:\Program Files\Java\jdk-21` (Replace with your actual JDK installation path).
6. Click OK.

## 2. Install Apache Maven
1. **Download:** Go to the [Apache Maven Download Page](https://maven.apache.org/download.cgi) and download the **Binary zip archive** (e.g., `apache-maven-3.9.6-bin.zip`).
2. **Extract:** Extract the zip file to your preferred location, for example: `C:\apache-maven`.
3. **Add to PATH:** 
   - Open the **"Environment Variables"** window again.
   - Under User Variables or System Variables, find the `Path` variable, select it, and click **Edit**.
   - Click **New** and add the path to the Maven `bin` directory: `C:\apache-maven\bin`
   - Click OK to save.

## 3. Verify Installation
1. Open a **new** terminal window (PowerShell or Command Prompt).
2. Run the following command:
   ```bash
   mvn -v
   ```
3. It should print out the version of Maven and the Java version it is using (e.g., `Apache Maven 3.9.x`). If it says `mvn is not recognized`, Maven is not in your `PATH`. If it exits abruptly with no output, your `JAVA_HOME` is likely missing or incorrect.

## 4. Setting up the Database
1. Run the `schema.sql` script into your pgAdmin or PostgreSQL shell:
   ```bash
   psql -U your_username -d postgres -f schema.sql
   ```

## 5. Running the Application
Once Maven and Database are configured, you can run the web server:
1. Open terminal in the project root (`e:\Code\J\java_password_gen`).
2. Build and run:
   ```bash
   mvn clean package
   mvn jetty:run
   ```
3. Open your browser to `http://localhost:8081/`.
