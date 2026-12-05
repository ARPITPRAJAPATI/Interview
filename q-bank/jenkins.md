# JENKINS INTERVIEW NOTES
### Backend / DevOps Preparation

---

## 1. What is Jenkins?

**Jenkins** is an open-source automation server used to automate software development tasks.

### Main Uses
- Build application.
- Run automated tests.
- Perform code quality checks.
- Build Docker images.
- Deploy applications.
- Automate CI/CD pipelines.

### Example
When I push new code to GitHub:

1. Jenkins detects the code change.
2. Downloads the latest code.
3. Installs dependencies.
4. Runs tests.
5. Builds a Docker image.
6. Deploys the application.

**Use Case:** Automating the complete software delivery process.

---

## 2. What is CI/CD?

CI/CD stands for:

- **CI – Continuous Integration**
- **CD – Continuous Delivery / Continuous Deployment**

### Continuous Integration (CI)
Developers frequently merge code into a shared repository.

Whenever new code is pushed:
- Build runs automatically.
- Tests run automatically.
- Integration issues are detected early.

### Continuous Delivery
- Code is automatically built and tested.
- Application is kept ready for production.
- Final production deployment usually requires manual approval.

### Continuous Deployment
- Code is automatically built and tested.
- Every change that passes the required checks is automatically deployed to production.
- No manual production approval is required.

### Difference

| CI | Continuous Delivery | Continuous Deployment |
|---|---|---|
| Build and test | Build, test and prepare release | Build, test and deploy |
| Detect issues early | Keep code release-ready | Automatically release validated changes |
| Deployment is separate | Production approval is generally manual | Production deployment is automatic |

---

## 3. What is a Jenkins Pipeline?

A Jenkins Pipeline is a collection of automated steps that define how an application is built, tested and deployed.

### Common Pipeline Stages

1. Checkout – Get source code from Git.
2. Build – Install dependencies and prepare application.
3. Test – Run automated tests.
4. Quality Check – Perform code quality and security checks.
5. Docker Build – Create Docker image.
6. Push – Upload image to container registry.
7. Deploy – Deploy application.
8. Verify – Check application health.

**Use Case:** Automate the complete deployment process.

---

## 4. What is Jenkinsfile?

A **Jenkinsfile** is a file that defines the Jenkins Pipeline as code.

- Written using Jenkins Pipeline syntax (Groovy-based DSL).
- Usually stored in the root directory of the Git repository.
- Pipeline changes can be tracked using Git.
- Makes pipelines reusable and maintainable.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'npm ci'
            }
        }

        stage('Test') {
            steps {
                sh 'npm test'
            }
        }
    }
}
```

**Use Case:** Store CI/CD configuration along with application source code.

---

## 5. What is Jenkins Architecture?

Jenkins mainly follows a Controller-Agent architecture.

### Controller
- Main Jenkins server.
- Manages jobs and pipelines.
- Schedules builds.
- Manages agents.
- Stores Jenkins configuration.

### Agent
- Machine or environment where build tasks execute.
- Executes pipeline steps assigned by the controller.
- Can run on separate machines or containers.

### Executor
- An execution slot on an agent.
- Each executor can run one build at a time.

### Simple Flow

```text
Developer
    |
    v
GitHub Repository
    |
    v
Jenkins Controller
    |
    v
Jenkins Agent
    |
    v
Build -> Test -> Deploy
```

**Important:** The controller coordinates the work. Build execution generally happens on agents.

---

## 6. What is the difference between Freestyle Project and Pipeline?

| Freestyle Project | Pipeline |
|---|---|
| Configured mainly through Jenkins UI | Defined using pipeline code |
| Suitable for simple jobs | Suitable for complex workflows |
| Difficult to maintain as workflows grow | Easier to maintain and version-control |
| Limited pipeline flexibility | Supports stages, parallel execution and conditions |

**Use Case:**
- Freestyle: Simple scheduled backup job.
- Pipeline: Complete application CI/CD workflow.

---

## 7. What are Declarative and Scripted Pipelines?

### Declarative Pipeline
- Uses structured syntax.
- Easier to read and maintain.
- Provides predefined pipeline sections.
- Recommended for most standard pipelines.

### Scripted Pipeline
- Uses more Groovy programming logic.
- Provides greater flexibility.
- Useful for complex custom workflows.

### Difference

| Declarative | Scripted |
|---|---|
| Structured syntax | More flexible syntax |
| Easier for beginners | Requires more Groovy knowledge |
| Uses `pipeline {}` | Commonly uses `node {}` |

---

## 8. Important Jenkins Pipeline Components

### `pipeline`
Defines the complete pipeline.

### `agent`
Specifies where the pipeline or stage will execute.

Examples:
- `agent any` – Any available agent.
- `agent none` – No global agent; stages can define their own.
- `agent { label 'linux' }` – Agent with a specific label.

### `stages`
Contains all pipeline stages.

### `stage`
Represents one logical phase of the pipeline.

### `steps`
Contains commands executed inside a stage.

### `post`
Defines actions after pipeline or stage completion.

Example:

```groovy
pipeline {
    agent any

    stages {
        stage('Build') {
            steps {
                sh 'npm ci'
            }
        }
    }

    post {
        success {
            echo 'Build successful'
        }

        failure {
            echo 'Build failed'
        }
    }
}
```

---

## 9. What are Jenkins Build Triggers?

Build triggers decide when a Jenkins job or pipeline should start.

### Types

1. **Manual Trigger**
   - Developer starts the job manually.

2. **Webhook**
   - GitHub sends an event to Jenkins when code is pushed.
   - Pipeline starts based on that event.

3. **Poll SCM**
   - Jenkins periodically checks the repository for changes.

4. **Scheduled Trigger**
   - Pipeline runs at a scheduled time using cron syntax.

5. **Upstream Trigger**
   - One job starts after another job completes.

**Use Case:** Automatically start KubePay CI when code is pushed to GitHub.

---

## 10. Webhook vs Poll SCM

| Webhook | Poll SCM |
|---|---|
| GitHub sends an event to Jenkins | Jenkins checks GitHub periodically |
| Usually starts faster | Starts after the next scheduled check |
| Avoids unnecessary repeated checks | May perform checks even without changes |
| Requires webhook connectivity and configuration | Requires polling configuration |

**Example:**

- Webhook: GitHub notifies Jenkins immediately after a push.
- Poll SCM: Jenkins checks the repository every few minutes.

---

## 11. What are Jenkins Plugins?

Plugins extend Jenkins functionality and allow integration with other tools.

### Examples

- Git Plugin – Git repository integration.
- Pipeline Plugin – Pipeline functionality.
- Docker-related plugins – Docker integration.
- Kubernetes Plugin – Dynamic Jenkins agents in Kubernetes.
- Credentials Plugin – Secure credential management.

**Use Case:** Integrating Jenkins with GitHub, Docker, Kubernetes and notification tools.

---

## 12. What is JENKINS_HOME?

`JENKINS_HOME` is the main directory where Jenkins stores its data.

### It Contains
- Job configurations.
- Pipeline-related data.
- Build history.
- Plugins.
- Credentials and configuration data.

### Common Locations
- Linux package installation: `/var/lib/jenkins`
- Docker installation: `/var/jenkins_home`

The location depends on the installation method.

**Use Case:** Important for Jenkins backup, restoration and migration.

---

## 13. What is the Default Jenkins Port?

Jenkins commonly uses port **8080** by default.

Example:

```text
http://localhost:8080
```

The port can be changed through Jenkins configuration.

**Use Case:** Accessing the Jenkins web interface.

---

## 14. What are Jenkins Credentials?

Jenkins Credentials are used to securely store sensitive information.

### Examples
- GitHub Personal Access Token.
- Docker Registry Password.
- AWS Credentials.
- SSH Private Keys.
- API Tokens.

### Best Practices
- Never hardcode passwords in Jenkinsfile.
- Store secrets in Jenkins Credentials.
- Access them using credential IDs.
- Give permissions only to authorized users.
- Avoid printing secrets in console logs.

**Use Case:** Jenkins needs AWS access to push Docker images to Amazon ECR.

---

## 15. What are Environment Variables in Jenkins?

Environment variables store values that can be accessed during pipeline execution.

Examples:

- `BUILD_NUMBER` – Current build number.
- `JOB_NAME` – Name of the Jenkins job.
- `WORKSPACE` – Directory where the job runs.
- `BUILD_URL` – URL of the current build.

Example:

```groovy
echo "Build Number: ${env.BUILD_NUMBER}"
```

**Use Case:** Using build information inside scripts and deployment steps.

---

## 16. What are Build Artifacts?

Build artifacts are the output files generated during the build process.

### Examples
- JAR files.
- ZIP files.
- Compiled binaries.
- Docker images.

### Artifact Flow

```text
Source Code
    |
    v
Build
    |
    v
Artifact Generated
    |
    v
Artifact Stored
    |
    v
Deployment
```

**Use Case:** Store and reuse a tested application build during deployment.

---

## 17. What is a Multibranch Pipeline?

A Multibranch Pipeline automatically discovers branches in a Git repository and creates pipelines for them.

### Example
Repository contains:
- main
- develop
- feature/payment
- feature/login

Jenkins can discover these branches and execute their respective pipelines.

**Use Case:** Running separate CI pipelines for different development branches.

---

## 18. What is Parallel Execution in Jenkins?

Parallel execution allows multiple independent pipeline tasks to run simultaneously.

### Example

```text
                 Pipeline
                    |
          ---------------------
          |         |         |
       Unit Test  Security  Code Quality
          |         |         |
          ---------------------
                    |
                 Deploy
```

**Benefits**
- Reduces pipeline execution time.
- Uses available agents efficiently.
- Useful for large projects.

**Important:** Dependent tasks should execute in the correct order.

---

## 19. What are `when` and `input` in Jenkins?

### `when`
Runs a stage only when a specified condition is satisfied.

Example:

```groovy
when {
    branch 'main'
}
```

Meaning: Run this stage only for the main branch.

### `input`
Pauses the pipeline and waits for manual approval.

**Use Case:** Ask for approval before deploying a new version to production.

---

## 20. What is Jenkins Shared Library?

A Shared Library contains reusable pipeline code that can be used across multiple Jenkins projects.

### Why Use It?
- Avoid duplicate pipeline code.
- Maintain common build logic.
- Standardize CI/CD workflows.
- Make pipeline maintenance easier.

**Example:** Multiple services can use the same reusable Docker build and deployment functions.

---

## 21. How does Jenkins integrate with Git?

### Workflow

1. Developer pushes code to GitHub.
2. GitHub sends a webhook to Jenkins.
3. Jenkins starts the pipeline.
4. Jenkins checks out the latest source code.
5. Build and test stages execute.
6. Deployment starts if required checks pass.

**Important:** Git stores and manages source code. Jenkins automates the workflow around that code.

---

## 22. How does Jenkins integrate with Docker?

Jenkins can automate Docker image creation and publishing.

### Workflow

```text
GitHub
   |
   v
Jenkins
   |
   v
Build Application
   |
   v
Run Tests
   |
   v
Build Docker Image
   |
   v
Push Image to Registry
```

### Common Commands

```bash
docker build -t kubepay:v1 .
docker login
docker push kubepay:v1
```

**Use Case:** Automatically build and publish a new KubePay Docker image after successful tests.

---

## 23. How does Jenkins integrate with Kubernetes?

Jenkins can automate application deployment to Kubernetes.

### Workflow

1. Jenkins builds the application.
2. Docker image is created.
3. Image is pushed to a registry.
4. Jenkins updates Kubernetes deployment configuration.
5. Kubernetes creates or updates application Pods.
6. Jenkins verifies rollout status.

### Useful Commands

```bash
kubectl apply -f deployment.yaml

kubectl rollout status deployment/kubepay

kubectl get pods
```

**Important Difference:**

- Jenkins Kubernetes Plugin: Can create dynamic Jenkins agents inside Kubernetes.
- Jenkins deploying to Kubernetes: Uses Kubernetes access to deploy the application.

These are two different use cases.

---

## 24. How does Jenkins integrate with AWS?

Jenkins can interact with AWS services using AWS CLI, SDKs or suitable plugins.

### Examples
- Amazon ECR – Store Docker images.
- Amazon EKS – Run Kubernetes applications.
- Amazon S3 – Store build artifacts or backups.
- EC2 – Host Jenkins or application workloads.

### Example Workflow

```text
Jenkins
   |
   v
Build Docker Image
   |
   v
Push Image to Amazon ECR
   |
   v
Deploy to Amazon EKS
```

**Security:** Prefer IAM roles with limited permissions where possible. Never hardcode AWS access keys.

---

## 25. What is Jenkins Configuration as Code (JCasC)?

JCasC allows Jenkins configuration to be defined in YAML files instead of configuring everything manually through the UI.

### Benefits
- Repeatable Jenkins setup.
- Version-controlled configuration.
- Easier recovery and migration.
- Consistent configuration across environments.

---

## 26. How do you secure Jenkins?

### Important Security Practices

1. Enable authentication.
2. Use Role-Based Access Control (RBAC).
3. Follow the principle of least privilege.
4. Store secrets in Jenkins Credentials.
5. Regularly update Jenkins and plugins.
6. Use HTTPS through a properly configured reverse proxy.
7. Restrict network access to Jenkins.
8. Avoid running unnecessary jobs on the controller.

**Principle of Least Privilege:** Give users and services only the permissions they actually need.

---

## 27. How do you back up Jenkins?

Jenkins data is mainly stored inside `JENKINS_HOME`.

### Backup Includes
- Job configurations.
- Pipeline configurations.
- Build history, if required.
- Plugins and configuration.
- Required credentials and secrets.

### Common Methods
- Back up `JENKINS_HOME`.
- Use persistent Docker volumes.
- Take storage snapshots.
- Store backups securely.

**Important:** Test restoration. A backup is useful only if it can actually be restored.

---

## 28. Jenkins vs GitHub Actions

| Jenkins | GitHub Actions |
|---|---|
| Open-source automation server | GitHub-native automation platform |
| Can be self-hosted | Supports GitHub-hosted and self-hosted runners |
| Uses plugins | Uses actions and workflows |
| Requires Jenkins setup and maintenance when self-hosted | Integrates directly with GitHub repositories |

**Remember:** Both can implement CI/CD. The choice depends on project requirements, infrastructure and maintenance needs.

---

# SCENARIO-BASED JENKINS QUESTIONS

## 29. Jenkins Build is Failing. What Will You Do?

1. Open Jenkins Console Output.
2. Find the exact error message.
3. Identify the failed stage.
4. Check recent code changes.
5. Verify dependencies and environment configuration.
6. Reproduce the issue locally if possible.
7. Fix the root cause.
8. Run the pipeline again.

**Important:** Do not blindly rerun a failed pipeline without understanding the error.

---

## 30. Jenkins Webhook is Not Triggering the Pipeline.

Check:

1. GitHub webhook URL.
2. Jenkins webhook configuration.
3. Network connectivity.
4. Jenkins job trigger settings.
5. GitHub webhook delivery response.
6. Jenkins logs.

**Possible Cause:** Incorrect webhook URL or Jenkins server not reachable from GitHub.

---

## 31. No Jenkins Agent is Available.

Possible reasons:

- Agent is offline.
- Agent label does not match.
- No free executor is available.
- Agent has connectivity problems.

**Solution:**
1. Check agent status.
2. Verify agent labels.
3. Check available executors.
4. Check agent logs and connectivity.

---

## 32. Pipeline Fails Due to Missing Dependencies.

1. Check dependency configuration.
2. Verify package versions.
3. Check package registry connectivity.
4. Ensure dependencies are installed.
5. Use lock files to maintain consistent versions.

For Node.js projects:

```bash
npm ci
```

`npm ci` installs dependencies based on the lock file and is suitable for repeatable CI builds.

---

## 33. Pipeline Works Locally but Fails in Jenkins.

Possible reasons:

- Different Node.js versions.
- Missing environment variables.
- Different operating systems.
- Missing dependencies.
- Incorrect file permissions.
- Different configuration.

**Solution:** Maintain consistent build environments and investigate the Jenkins agent configuration.

---

# KUBEPAY CI/CD FLOW

## 34. How Would You Design CI/CD for KubePay?

KubePay is a Node.js banking backend application.

### Proposed Pipeline

```text
Developer Pushes Code
          |
          v
     GitHub Repository
          |
          v
       Webhook
          |
          v
        Jenkins
          |
          v
      Checkout Code
          |
          v
     Install Dependencies
          |
          v
      Run Unit Tests
          |
          v
    Security / Quality Checks
          |
          v
     Build Docker Image
          |
          v
     Push Image to ECR
          |
          v
    Deploy to Kubernetes
          |
          v
      Health Verification
          |
          v
       Deployment Done
```

### Important Testing Areas
- Authentication.
- Account creation.
- Deposit and transfer logic.
- Balance calculation.
- Ledger consistency.
- Idempotency, if implemented.

### Important Deployment Checks
- Correct image version.
- Pod readiness.
- Application health.
- API response.
- Logs and errors.

### Interview Answer

"For KubePay, I would use Jenkins to automate the CI/CD workflow. Whenever code is pushed to GitHub, a webhook triggers the pipeline. Jenkins checks out the code, installs Node.js dependencies, runs automated tests and performs configured quality or security checks. After successful validation, it builds a Docker image and pushes it to a container registry. The deployment stage updates the Kubernetes application and verifies rollout health. If an important stage fails, the pipeline should stop before moving to the next stage."

**Important:** Mention only the stages you have actually implemented as completed work. Describe the remaining stages as planned or designed.

---

# QUICK REVISION

| Topic | Remember |
|---|---|
| Jenkins | Automation server |
| Jenkinsfile | Pipeline as Code |
| Controller | Manages and schedules |
| Agent | Executes build tasks |
| Executor | Runs one build at a time |
| Pipeline | Automated workflow |
| Stage | Logical pipeline phase |
| Step | Individual command/action |
| Webhook | Event-based trigger |
| Poll SCM | Periodic repository checking |
| Artifact | Build output |
| Plugin | Extends Jenkins functionality |
| JENKINS_HOME | Jenkins data directory |
| Credentials | Secure secret storage |
| Multibranch | Pipeline for multiple branches |
| JCasC | Jenkins configuration as code |
| RBAC | Role-based access control |

