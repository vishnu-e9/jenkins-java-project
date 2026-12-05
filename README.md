# Jenkins Java CI/CD Project (`netflix-deploy`)

A Java 11 Maven web application (`WAR` packaging) configured for automated CI/CD build, unit testing, artifact packaging, and deployment pipelines in **Jenkins**.

## Overview

- **Build Tool & Packaging:** Apache Maven (`NETFLIX` `.war` artifact, Java 11 via `maven-compiler-plugin` `3.8.1` and `maven-war-plugin` `3.3.1`)
- **Testing:** JUnit (`CalculatorTest.java`)
- **Web Interface:** JSP & CSS (`index.jsp`, `style.css`, `WEB-INF/web.xml`)
- **CI/CD Automation:** Automated 5-stage Jenkins pipeline (`netflix-deploy` on Jenkins `2.541.2`)

## CI/CD Pipeline (`netflix-deploy`)

The Jenkins pipeline automates source checkout, compilation, automated testing, `.war` artifact packaging, and deployment across every commit:

| Stage | Purpose | Verified Build Timing (Builds #1 – #3) |
| :--- | :--- | :--- |
| **1. Checkout** | Pulls latest commits from the `master` branch | `975ms` – `3s` |
| **2. Build** | Compiles Java 11 source files via Maven | `1s` – `12s` |
| **3. Test** | Executes JUnit test suite (`CalculatorTest`) | `2s` – `4s` |
| **4. Package Artifact** | Packages the deployable `.war` artifact (`maven-war-plugin`) | `2s` – `4s` |
| **5. Deploy** | Deploys the packaged web application artifact | `772ms` – `966ms` |

- **Pipeline Result:** Verified passing across sequential builds (`#1`, `#2`, `#3`) with ~14s average end-to-end execution after initial build caching.

## Project Structure

```text
jenkins-java-project/
├── pom.xml
└── src/
    ├── main/
    │   ├── java/in/javahome/myweb/controller/Calculator.java
    │   └── webapp/
    │       ├── WEB-INF/web.xml
    │       ├── index.jsp
    │       └── style.css
    └── test/
        └── java/in/javahome/myweb/controller/CalculatorTest.java
```

## Local Build & Test

```bash
# Run unit tests
mvn clean test

# Build deployable WAR artifact
mvn clean package
```
