# Problem Statement

The current Coffee App is missing continuous integration, code quality assurance, testing, and deployment processes. Absence of these processes can result in collaboration issues, high values for Diff Time, and extended cycles for development to release.

This is because, with the increase in the scale at which Coffee App operates, it is integral that it follows a standardized DevOps pipeline that enables it to have faster integration, efficient deployment, and release operations.  To provide robustness and scalability, the application should be easily deployed horizontally across several servers, including all essential dependencies.

Our proposed solution is to build and execute a comprehensive DevOps workflow for the Coffee App that enables automation throughout the entire software delivery life cycle for software developers. This workflow will incorporate GitHub Actions to automate the software life cycle, including a linting step and a test step for maintaining code quality. We will integrate an Ansible playbook to configure testing and production infrastructures for deployment. The production deployment will be triggered by a PR being merged into the release branch, which will automatically deploy the build to staging and then to production. Additionally, the main and release branches would have branch protection with code reviews and passing CI before it is able to merge into the target branch.

# Use Case
Deployment pipeline to staging and prod environments is triggered through PR being merged in the release branch

## 1. Preconditions

a. Branch protection is enabled for the main & release branch.

b. GitHub Actions workflow, self-hosted GitHub runner, and Ansible playbook are configured.

c. Staging and prod environments are configured and ready.

## 2. Main Flow

a. Developer merges a PR to the release branch, which triggers the GitHub Actions to execute the deployment pipeline. [S1][S2]

b. Ansible playbook configures the staging environment, deploys the new build, and runs automated smoke tests. [S3][S4][S5]

c. If staging deployment and tests pass, then the pipeline proceeds to deploy the same build to the production environment and run automated smoke tests. [S6][S7]

d. Deployment status and results are notified to developers via email. [S8]

## 3. Subflows

[S1] Developer merges the PR on the release branch.

[S2] This merge event triggers GitHub Actions for the deployment pipeline.

[S3] A build is created for the Coffee Shop app.

[S4] CI/CD pipeline triggers Ansible playbook to configure and validate staging servers, including installation of project dependencies, and deploys the code to staging.

[S5] If successful, the CI/CD pipeline runs automated smoke tests on the staging environment.

[S6] If successful, Ansible deploys the same build to production.

[S7] If successful, CI/CD pipeline runs production-safe automated smoke tests on the production environment.

[S8] Logs, metrics, and results are published in GitHub and send notification mail to maintainers and the tag creator.

## 4. Alternative Flows

[E1] Build creation fails - pipeline halts, and the developer(tag creator and maintainer) is notified via email.

[E2] Deployment to staging fails - pipeline halts, and the developer is notified via email.

[E3] Smoke tests fail in the staging environment - deployment to production is skipped, and the developer is notified via email.

[E4] Deployment to production fails - rollback procedure is triggered using the previous stable release tag.

[E5] Smoke tests fail in production environment - rollback procedure is triggered using the previous stable release tag.


# Pipeline Design

## Pipeline Diagram

![Design Pipeline - Page 2 (1)](https://github.ncsu.edu/TAYDevops/Coffee-shop/assets/36584/fc33a96b-2dea-479d-94ff-dea9b5962baa)

## Architecture Components

The main pipeline will get triggered when a PR is merged on the release branch. We will use a self-hosted GitHub Runner. An automated GitHub Actions workflow will be triggered on pr merge, which will have the following pipeline jobs:-

**a. Linting:** We will use ESLint to ensure the best style guidelines and practices are followed in the project, and this job will also run for any PR raised to maintain the code quality.

**b. Unit Testing/Code Coverage:** We will use Jest to maintain code quality and test coverage. We will use a particular threshold value for code coverage, and this job will also run for any PR raised to maintain the code quality.

**c. Build:** In this step, we install all the npm project dependencies and use WebPack to create an optimized build for the project. This job will also run for any PR raise to ensure that the build is not broken. 

**d. Deploy to Staging:** We will use Ansible to configure our staging environment, which will be a VCL Linux server. We will use Docker to containerize the build created in the previous job and deploy it on the machine.

**e. Staging Smoke Tests:** We will execute smoke tests on the staging environment to validate all API endpoints.

**f. Deploy to Production:** We will use Ansible to configure our production environment, which will be a VCL Linux server. We will use Docker to containerize the build created in the previous job and deploy it on the machine. On failure, the pipeline will be skipped to the rollback job.

**g: Production Smoke Tests:** We will execute smoke tests on the production environment to validate all API endpoints. We will ensure that no production data is updated. On failure, the pipeline will be skipped to the rollback job.

**h: Rollback to Previous Stable Tag:** This will only be triggered when the production deployment or production smoke tests fail. This will pick up the previous tag build and perform smoke tests of the previous tag's pipeline.

**Server Environment (Staging & Production)**

Our pipeline diagram also shows a server for staging and production environments which is configured with various services by Ansible. This ensures that we have a consistent server environment for staging and production. The various components which we will use in our server are:

Docker: Ansible will ensure Docker is installed and running. We will containerize our coffee app using Docker and run it.

MySQL: We will configure our app to connect to the MySQL database instance.

Grafana: We will use this for monitoring and visualization of logs and activity in our environments.

Loki: We will use this tool for log aggregation. We will send container and application logs to Loki which will allow us to analyze them within Grafana.

Grafana and Loki will provide logging/monitoring of the staging and production environments. Additionally, we will implement a configuration utility setup and dashboard that will help us control the application configuration and features on a specific server, which will allow us to do dark launching and toggling features as required.

## Constraints

**Code Quality**: All pull requests must pass linting and unit test checks before merging, and a minimum test coverage threshold is enforced.

**Versioning:** Each release needs a unique version tag for traceability and rollback.

**Security:** Credentials and keys must be stored securely using GitHub secrets.