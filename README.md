# Cross-Platform App Deployment Pipeline

An enterprise-grade, declarative CI/CD automation repository written in **Groovy DSL** for **Jenkins**. This project models the complete orchestration lifecycle of a cross-platform application from source code integration to secure artifact deployment.

## 🔄 Pipeline Workflow
The pipeline acts as a continuous quality gate, executing distinct automated stages to ensure only stable, scanned code reaches production:

 ```text
  [Code Push] ──> [Lint & Test] ──> [Build Container] ──> [Security Scan] ──> [Registry Push] ──> [Live Deploy]
 ```
---

## 🏗️ Detailed Pipeline Stages

*   **Cloning Source:** Securely authenticates and checks out code repositories natively.
*   **Code Linting & Testing:** Validates semantic formatting, styling guidelines, and executes unit test frameworks to catch breaking changes early.
*   **Build Docker Image:** Uses runtime variables and unique Jenkins environment build numbers (`${BUILD_NUMBER}`) to tag immutable container artifacts.
*   **Security Scanning (Trivy integration):** Parses internal container images for CVE vulnerabilities and exposed secrets prior to registry caching.
*   **Push to Registry:** Securely injects credentials using Jenkins Credentials Provider wrapper to push verified, production-ready images to DockerHub or AWS ECR.
*   **Deploy to Production:** Orchestrates target infrastructure updates or schedules blue/green environment context restarts.

---

## 📋 File Structures Included

### `Jenkinsfile`
A declarative pipeline framework written to run inside a Jenkins automation engine. Features include:
*   Centralized environment variables management.
*   Secure credential handling blocks to guard API/Access tokens.
*   Robust `post` actions processing execution cleanup (`cleanWs()`) and tracking runtime system failures.

---

## 🛠️ Setting Up in Jenkins

1. Create a new **Pipeline** item in your Jenkins Dashboard.
2. Under the **Definition** section, select **Pipeline script from SCM**.
3. Choose **Git** as your SCM and paste this repository link.
4. Set the script path to `Jenkinsfile` and specify your deployment branch (e.g., `*/main`).
5. Configure your environmental credentials (`docker-hub-credentials`) inside the Jenkins credentials manager to map seamlessly to the automated stages.

---

## 🎯 Core Competencies Demonstrated
*   **Automation Rigor:** Eliminating manual operational bottlenecks via infrastructure-as-code automation pipelines.
*   **DevSecOps Paradigm:** Integrating security code analysis layers straight into the compilation phase.
*   **Workspace Optimization:** Ensuring continuous agent cleanup to maintain lightweight cluster worker footprints.
