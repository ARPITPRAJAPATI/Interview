# CI/CD INTERVIEW NOTES
### Platform-Independent Concepts | Backend / DevOps

These concepts apply to Jenkins, GitHub Actions, GitLab CI/CD, Azure DevOps and other CI/CD platforms.

---

## 1. What is CI/CD?

**CI/CD = Continuous Integration + Continuous Delivery / Deployment**

### CI – Continuous Integration
- Developers frequently merge code into a shared repository.
- Every change triggers automated build and testing.
- Bugs and integration problems are detected early.

### Continuous Delivery
- Application is automatically built and tested.
- Code remains ready for production.
- Final production release usually needs manual approval.

### Continuous Deployment
- Every change that passes required checks is automatically deployed to production.
- No manual production approval is needed.

### Remember

```text
CI:
Code -> Build -> Test

Continuous Delivery:
Code -> Build -> Test -> Ready for Release

Continuous Deployment:
Code -> Build -> Test -> Automatic Production Deployment
```

---

## 2. What is a CI/CD Pipeline?

A CI/CD Pipeline is an automated workflow that moves code from development to deployment.

### Main Stages

| Stage | Purpose |
|---|---|
| Source | Get code from Git |
| Build | Prepare or package application |
| Test | Verify application functionality |
| Quality | Check code quality and security |
| Artifact | Store build output |
| Deploy | Release application |
| Monitor | Verify application health |

**Example:** Developer pushes KubePay code to GitHub. The pipeline automatically tests, builds and deploys it.

---

## 3. What is a Quality Gate?

A Quality Gate is a checkpoint that decides whether code can move to the next pipeline stage.

### Common Checks
- Build successful.
- Tests passed.
- No critical security vulnerabilities.
- Code quality requirements satisfied.
- Required approvals completed.

### Example

```text
Build
  |
  v
Test
  |
  v
Security Check
  |
  v
Quality Gate
  |
  |---- Failed -> Stop Pipeline
  |
  |---- Passed -> Continue Deployment
```

**Use Case:** Prevents low-quality or insecure code from reaching production.

---

## 4. What is Artifact Promotion?

Artifact Promotion means moving the same verified artifact through multiple environments.

### Example

```text
Build Docker Image
       |
       v
kubepay:v1.0
       |
       v
Development
       |
       v
Staging
       |
       v
Production
```

The same image is promoted instead of rebuilding it separately for each environment.

### Benefits
- Same artifact across environments.
- Fewer build-related differences.
- Better consistency.
- Easier debugging.

**Remember:** Build once, promote the same artifact.

---

## 5. What is Pipeline Parallelization?

Pipeline Parallelization means running independent tasks simultaneously.

### Example

```text
             Build
               |
       -----------------
       |       |       |
      Test  Security  Quality
       |       |       |
       -----------------
               |
            Deploy
```

### Benefits
- Reduces execution time.
- Uses resources efficiently.
- Useful for large projects.

**Important:** Dependent tasks must execute in the correct order.

---

## 6. What is Idempotency?

Idempotency means running the same operation multiple times produces the same final state without unintended changes.

### Example

```bash
kubectl apply -f deployment.yaml
```

Applying the same Kubernetes configuration repeatedly should maintain the desired state rather than create duplicate deployments.

### Benefits
- Safer retries.
- Consistent deployments.
- Fewer duplicate resources.
- Reduced configuration errors.

**Use Case:** A pipeline can retry a deployment operation without creating unnecessary resources, provided the operation is designed to be idempotent.

---

## 7. What is Pipeline Orchestration?

Pipeline Orchestration means coordinating different pipeline stages, jobs and tools in the correct order.

### Example

```text
Git
 |
 v
Build
 |
 v
Test
 |
 v
Security Scan
 |
 v
Docker Build
 |
 v
Registry
 |
 v
Deployment
 |
 v
Health Check
```

The CI/CD platform controls:
- Execution order.
- Job dependencies.
- Parallel tasks.
- Failure handling.
- Deployment approvals.

**Use Case:** Managing the complete software delivery workflow.

---

## 8. What is Immutable Infrastructure?

Immutable Infrastructure means not modifying existing deployed instances manually.

Instead, create a new version and replace the old one.

### Example

```text
Old Image: kubepay:v1
          |
          v
New Code Changes
          |
          v
Build New Image
          |
          v
New Image: kubepay:v2
          |
          v
Deploy New Version
```

### Benefits
- Consistent environments.
- Less configuration drift.
- Predictable deployments.
- Easier rollback.

**Use Case:** Docker and Kubernetes-based deployments.

---

## 9. What is Progressive Delivery?

Progressive Delivery means releasing a new application version gradually instead of exposing it to all users immediately.

### Common Techniques
- Canary Deployment.
- Blue-Green Deployment.
- Feature Flags.

### Example
KubePay introduces a new transaction verification feature.

1. Enable the feature for a small user group.
2. Monitor errors and performance.
3. Increase rollout gradually.
4. Enable it for everyone after successful validation.

**Use Case:** Reduce the risk of releasing new features.

---

## 10. What is Post-Deployment Monitoring?

Post-Deployment Monitoring means checking application health after deployment.

### What to Monitor?
- Application logs.
- CPU usage.
- Memory usage.
- API response time.
- Error rate.
- Health-check status.

### Example
KubePay deployment succeeds, but the transfer API starts returning errors.

Monitoring helps identify the problem and alert the team.

If required, the team can roll back to the previous stable version.

**Remember:** Successful deployment does not always mean a healthy application.

---

## 11. How are Environment-Specific Configurations Managed?

Different environments may require different configuration values.

### Example

| Setting | Development | Production |
|---|---|---|
| Database | Dev DB | Production DB |
| API URL | Dev URL | Production URL |
| Debug Mode | Enabled | Disabled |
| Credentials | Dev secrets | Production secrets |

### Common Methods
- Environment variables.
- Configuration files.
- CI/CD secret stores.
- Secret management systems.

**Important:** Never hardcode passwords, API keys or database credentials in source code.

---

## 12. What is GitOps?

GitOps is an approach in which Git acts as the source of truth for desired application and infrastructure configurations.

### Working

1. Developer pushes application code.
2. CI pipeline builds and tests the application.
3. Docker image is created.
4. Image is pushed to a container registry.
5. Deployment configuration in Git is updated.
6. Argo CD detects the change.
7. Argo CD synchronizes the Kubernetes cluster with the desired configuration.

### Benefits
- Version-controlled deployment configuration.
- Auditable changes.
- Easier rollback.
- Better consistency.
- Automated synchronization.

**Example Tools:** Argo CD, Flux.

---

## 13. CI/CD vs GitOps

| CI/CD | GitOps |
|---|---|
| Automates build, test and delivery | Manages desired deployment state through Git |
| Builds application artifacts | Synchronizes infrastructure/application configuration |
| Can deploy applications | GitOps tools reconcile the cluster with Git |
| Jenkins, GitHub Actions | Argo CD, Flux |

**Important:** GitOps does not replace CI. Both can work together.

---

## 14. What is Infrastructure as Code (IaC)?

Infrastructure as Code means creating and managing infrastructure through code instead of manual configuration.

### Tools
- Terraform.
- AWS CloudFormation.
- Pulumi.

### Example

For KubePay, infrastructure can include:
- VPC.
- Subnets.
- Security Groups.
- EC2.
- EKS Cluster.

These resources can be defined in configuration files and stored in Git.

### Benefits
- Repeatable infrastructure.
- Reduced manual errors.
- Version-controlled changes.
- Consistent environments.

**Use Case:** Automatically provision cloud infrastructure through a controlled pipeline.

---

## 15. What is an SBOM?

SBOM stands for **Software Bill of Materials**.

It is a list of software components and dependencies used in an application.

### Example

KubePay may use:
- Express.
- Mongoose.
- JWT libraries.
- Other npm packages.

An SBOM records components and their versions.

### Importance
- Identifies third-party dependencies.
- Helps detect vulnerable libraries.
- Improves software transparency.
- Supports security audits.

---

## 16. What is Software Supply Chain Security?

Software Supply Chain Security means protecting the complete software development and delivery process.

### Areas to Secure
- Source code.
- Third-party dependencies.
- Build environment.
- Docker images.
- Artifact repositories.
- Deployment credentials.

### Important Practices
- Dependency scanning.
- Secret scanning.
- Container image scanning.
- Artifact signing.
- Least-privilege permissions.
- Secure build environments.

**Use Case:** Prevent vulnerable or untrusted software from reaching production.

---

## 17. What are Ephemeral Environments?

Ephemeral Environments are temporary environments created for testing a particular feature or pull request.

They are deleted after the work is completed.

### Example

A developer creates a pull request for a new KubePay feature.

1. Pipeline creates a temporary environment.
2. New feature is deployed.
3. Integration tests are executed.
4. Reviewers test the feature.
5. Environment is deleted after the pull request is closed or merged.

### Benefits
- Isolated testing.
- Fewer conflicts.
- Better feature validation.
- Reduced permanent infrastructure requirements.

---

## 18. How do you design CI/CD for a Microservices Application?

For microservices, each service can have an independent pipeline.

### Example Services
- Authentication Service.
- Payment Service.
- Notification Service.

### Pipeline for Each Service

```text
Checkout
   |
   v
Build
   |
   v
Unit Tests
   |
   v
Security Scan
   |
   v
Docker Image
   |
   v
Container Registry
   |
   v
Deployment
```

### Important Practices
- Independent pipelines.
- Reusable pipeline templates.
- Parallel execution.
- Centralized artifact storage.
- Separate deployment configurations.
- Monitoring and rollback.

**Benefit:** Changes in one service do not always require rebuilding the entire application.

---

# SCENARIO-BASED CI/CD NOTES

## 19. Pipeline is Failing Frequently. How Will You Troubleshoot?

### Steps
1. Check pipeline logs.
2. Identify the failed stage.
3. Check recent code changes.
4. Verify dependencies.
5. Check environment configuration.
6. Reproduce the issue locally.
7. Fix the root cause.
8. Rerun the pipeline.

**Remember:** Find the root cause instead of blindly rerunning builds.

---

## 20. Staging Deployment Works but Production Deployment Fails.

### Possible Causes
- Different environment variables.
- Database configuration mismatch.
- Missing production secrets.
- Different resource limits.
- Network or permission issues.

### Solution
1. Compare environment configurations.
2. Check production logs.
3. Verify secrets and permissions.
4. Check resource availability.
5. Fix the configuration.
6. Redeploy and verify health.

---

## 21. Pipeline Hangs or Times Out.

### Possible Causes
- External API not responding.
- Network issue.
- Insufficient CPU or memory.
- Script stuck in an infinite loop.
- Unresponsive deployment command.

### Solution
1. Identify the stuck stage.
2. Check logs.
3. Verify external service availability.
4. Check system resources.
5. Run the command independently.
6. Configure appropriate timeouts.

---

## 22. Tests Pass Sometimes and Fail Sometimes.

This is called a **Flaky Test**.

### Possible Causes
- Timing issues.
- Race conditions.
- Unstable external services.
- Shared test data.
- Inconsistent testing environments.

### Solution
1. Run the test multiple times.
2. Identify the inconsistent behavior.
3. Check test dependencies.
4. Use mocks where appropriate.
5. Fix synchronization and test isolation.
6. Track flaky tests until permanently fixed.

**Important:** Retries can help identify transient failures, but they do not fix the root cause.

---

## 23. Deployment Fails Due to Permission Denied.

### Possible Causes
- Incorrect user permissions.
- Missing SSH permissions.
- Incorrect file ownership.
- Missing cloud IAM permissions.
- Incorrect Kubernetes RBAC permissions.

### Solution
1. Identify the account used by the pipeline.
2. Check its permissions.
3. Verify file and directory access.
4. Check IAM or Kubernetes RBAC policies.
5. Grant only the required permissions.
6. Run deployment again.

---

## 24. CI/CD Pipeline is Too Slow.

### Optimization
- Run independent tasks in parallel.
- Cache dependencies.
- Remove unnecessary steps.
- Optimize Dockerfile layers.
- Use suitable build agents.
- Avoid rebuilding unchanged components.
- Monitor stage execution time.

**Goal:** Reduce execution time without compromising reliability.

---

## 25. Deployment Fails Due to Dependency Conflicts.

### Possible Causes
- Different package versions.
- Missing dependencies.
- Incorrect lock files.
- Incompatible indirect dependencies.

### Solution
1. Check dependency configuration.
2. Read build logs.
3. Verify package versions.
4. Compare environments.
5. Use lock files.
6. Rebuild and test.

For Node.js:

```bash
npm ci
```

---

## 26. Security Scanner Finds Vulnerabilities.

### Solution
1. Read the security report.
2. Identify vulnerability severity.
3. Prioritize critical and high-risk issues.
4. Update vulnerable dependencies.
5. Rebuild the application.
6. Run security scanning again.
7. Verify the issue is resolved.

**Important:** Do not ignore critical vulnerabilities just to make the pipeline pass.

---

## 27. Rollback Fails After Deployment.

### Solution
1. Check deployment logs.
2. Verify the previous stable artifact exists.
3. Check Kubernetes deployment history.
4. Identify database or configuration changes.
5. Restore the previous stable version if possible.
6. Verify application health.
7. Investigate why rollback failed.

**Important:** Database schema changes may not always be safely reversible. Plan backward-compatible migrations.

---

## 28. Docker Build Fails in CI/CD.

### Possible Causes
- Incorrect Dockerfile.
- Missing files in build context.
- Incorrect file paths.
- Dependency installation failure.
- Docker daemon unavailable.
- Insufficient disk space.

### Solution
1. Check Docker build logs.
2. Verify Dockerfile instructions.
3. Check `.dockerignore`.
4. Verify required files.
5. Try building locally.
6. Fix the root cause.
7. Run the pipeline again.

---

## 29. External Dependency is Unavailable.

Examples:
- npm registry unavailable.
- Docker registry unavailable.
- Cloud API failure.
- External testing service unavailable.

### Solution
1. Identify the failed dependency.
2. Check network connectivity.
3. Verify service availability.
4. Use controlled retries with backoff for temporary failures.
5. Cache dependencies where appropriate.
6. Configure timeouts.
7. Use mocks for external services during testing where suitable.

**Important:** Retries should be controlled, especially for operations that may create duplicate resources or transactions.

---

## 30. Deployment Succeeds but Application Becomes Unhealthy.

### Solution
1. Check application logs.
2. Verify health endpoints.
3. Check CPU and memory.
4. Monitor API response time.
5. Check error rates.
6. Compare new and previous versions.
7. Roll back if necessary.
8. Investigate the root cause.

**Remember:** Deployment success and application health are two different things.

---

# KUBEPAY CI/CD ARCHITECTURE

## How Would You Explain Your CI/CD Workflow?

### Tools and Their Responsibilities

| Tool | Responsibility |
|---|---|
| Git / GitHub | Source code management |
| Jenkins | Pipeline automation |
| Docker | Application containerization |
| ECR / Docker Hub | Container image storage |
| Kubernetes / EKS | Container deployment and management |
| Argo CD | GitOps-based deployment synchronization |
| Monitoring Tools | Application and infrastructure monitoring |

### Complete Workflow

```text
Developer
    |
    v
GitHub
    |
    v
Jenkins Pipeline
    |
    v
Checkout Code
    |
    v
Install Dependencies
    |
    v
Run Tests
    |
    v
Security / Quality Checks
    |
    v
Build Docker Image
    |
    v
Push Image to Registry
    |
    v
Update Deployment Configuration
    |
    v
Argo CD Synchronization
    |
    v
Kubernetes / EKS
    |
    v
Health Checks and Monitoring
```

### Interview Explanation

"For my KubePay backend, I would use CI/CD to automate application testing and deployment. GitHub stores the source code, and Jenkins automates the pipeline. After a code change, the pipeline installs dependencies, runs tests and performs configured checks. It then builds a Docker image and pushes it to a container registry. For deployment, the Kubernetes configuration is updated, and Argo CD can synchronize the desired state with the cluster. After deployment, I verify application health through logs and health checks."

**Note:** Explain the actual implementation honestly. Do not present planned stages as completed work.

---

# QUICK REVISION TABLE

| Concept | Meaning |
|---|---|
| CI | Frequently integrate and test code |
| Continuous Delivery | Keep application ready for release |
| Continuous Deployment | Automatically deploy validated changes |
| Quality Gate | Checkpoint before next stage |
| Artifact Promotion | Move the same artifact between environments |
| Parallelization | Run independent tasks together |
| Idempotency | Repeated execution produces the same desired state |
| Orchestration | Coordinate pipeline stages |
| Immutable Infrastructure | Replace instances instead of modifying them |
| Progressive Delivery | Release changes gradually |
| GitOps | Git as source of truth for desired state |
| IaC | Manage infrastructure using code |
| SBOM | List of software components and dependencies |
| Ephemeral Environment | Temporary testing environment |
| Supply Chain Security | Secure the complete software delivery process |
| Post-Deployment Monitoring | Check application health after deployment |

---

# FINAL PREPARATION PRIORITY

### Must Understand
1. CI vs Continuous Delivery vs Continuous Deployment.
2. CI/CD Pipeline Stages.
3. Quality Gates.
4. Artifact Promotion.
5. Environment-Specific Configurations.
6. Pipeline Parallelization.
7. Idempotency.
8. Docker + Kubernetes in CI/CD.
9. GitOps.
10. Post-Deployment Monitoring.

### Good to Know
1. Immutable Infrastructure.
2. Progressive Delivery.
3. Infrastructure as Code.
4. SBOM.
5. Software Supply Chain Security.
6. Ephemeral Environments.
7. Microservices CI/CD.

### Scenario Practice
1. Pipeline Failure.
2. Production Deployment Failure.
3. Flaky Tests.
4. Permission Errors.
5. Slow Pipeline.
6. Docker Build Failure.
7. External Dependency Failure.
8. Rollback Failure.

**Preparation Rule:** For every concept, understand three things:

1. What is it?
2. Why do we use it?
3. Where would I use it in a real project?
