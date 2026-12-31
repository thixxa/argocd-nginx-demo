# Argo CD – GitOps Continuous Delivery

## 1. What is Argo CD?

Argo CD is an open-source, declarative GitOps continuous delivery tool designed for Kubernetes. It automates application deployment and ensures that the actual state of Kubernetes resources matches the desired state defined in a Git repository.

Argo CD continuously monitors Git repositories and Kubernetes clusters, detects differences, and provides mechanisms to synchronise application resources.

## 2. What is GitOps?

GitOps is an operational approach that uses Git as the single source of truth for application and infrastructure configurations.

The fundamental principles of GitOps are:

- Declarative configuration
- Version-controlled desired state
- Automated deployment
- Continuous reconciliation
- Auditable changes

Instead of manually modifying Kubernetes resources, developers update configuration files in Git repositories.

## 3. Why use Argo CD?

- Automated Kubernetes deployments
- Reduced manual intervention
- Consistent application environments
- Configuration drift detection
- Improved deployment visibility
- Version-controlled application configurations
- Simplified rollback and recovery
- Centralised multi-cluster management
- Improved deployment auditability
- Integration with existing CI/CD pipelines

## 4. Argo CD Architecture

Argo CD consists of several components that work together to manage application deployments.

| Component | Responsibility |
|---|---|
| API Server | Provides REST API, CLI access and web dashboard |
| Repository Server | Retrieves and generates manifests from Git repositories |
| Application Controller | Monitors applications and performs reconciliation |
| ApplicationSet Controller | Automates the creation of multiple applications |
| Redis | Provides caching |
| Dex | Provides authentication integration |
| Notifications Controller | Sends application-related notifications |

## 5. Important Argo CD Concepts

### Desired State

The expected application configuration defined in a Git repository.

### Live State

The actual configuration of resources running inside a Kubernetes cluster.

### Reconciliation

The continuous process of comparing the desired state with the live state and identifying or correcting differences.

### Configuration Drift

A situation where the live Kubernetes configuration differs from the desired configuration stored in Git.

### Source of Truth

The Git repository containing the authoritative desired application configuration.

## 6. Synchronisation Policies

### Manual Sync

Manual synchronisation requires a user to initiate the deployment of changes detected in Git.

Useful for:

- Controlled deployments
- Production approval processes
- Sensitive environments

### Automatic Sync

Automatic synchronisation allows Argo CD to deploy changes detected in Git without manual intervention.

```yaml
syncPolicy:
  automated:
    enabled: true
```

### Self-Healing

Self-healing automatically corrects configuration drift caused by manual changes to Kubernetes resources.

```yaml
syncPolicy:
  automated:
    selfHeal: true
```

For example, if Git specifies four replicas but someone manually changes Kubernetes to one replica, Argo CD can restore four replicas.

### Automatic Pruning

Automatic pruning removes managed Kubernetes resources when their definitions are deleted from Git.

```yaml
syncPolicy:
  automated:
    prune: true
```

Pruning should be configured carefully in production environments.

### Complete Automated Sync Policy

```yaml
syncPolicy:
  automated:
    enabled: true
    prune: true
    selfHeal: true
    allowEmpty: false
```

| Option | Description |
|---|---|
| `enabled` | Enables automatic synchronisation |
| `prune` | Removes resources deleted from Git |
| `selfHeal` | Corrects configuration drift |
| `allowEmpty` | Allows automatic pruning when the desired application contains no resources |

## 7. Application Status

Argo CD provides two primary types of application status.

### Sync Status

| Status | Description |
|---|---|
| Synced | Live resources match the desired state |
| OutOfSync | Live resources differ from the desired state |
| Unknown | Synchronisation status cannot be determined |

### Health Status

| Status | Description |
|---|---|
| Healthy | Application resources are healthy |
| Progressing | Resources are becoming ready |
| Degraded | Resources are experiencing problems |
| Missing | Expected resources do not exist |
| Suspended | Resources are suspended |
| Unknown | Resource health cannot be determined |

An application can be `Synced` but `Degraded` if Git contains an unhealthy application configuration.

## 8. Argo CD Custom Resources

### Application

Defines the source repository, destination cluster, application configuration and synchronisation policies.

### AppProject

Provides logical grouping and security boundaries for applications.

AppProjects can restrict:

- Source repositories
- Destination clusters
- Destination namespaces
- Allowed Kubernetes resources
- Application permissions

### ApplicationSet

Automates the creation and management of multiple Argo CD Applications using templates and generators.

Common use cases include:

- Multi-cluster deployments
- Multiple environments
- Microservice deployments
- Large-scale application management

## 9. Supported Configuration Tools

Argo CD supports several Kubernetes configuration management approaches.

| Tool | Description |
|---|---|
| YAML | Standard Kubernetes manifests |
| Helm | Template-based Kubernetes packaging |
| Kustomize | Customisation of Kubernetes manifests |
| Jsonnet | Programmable configuration generation |
| Config Management Plugins | Custom manifest generation |

## 10. Rollback and Recovery

Argo CD supports deployment history and application rollback.

In a GitOps workflow, reverting a Git commit is generally preferred because it maintains Git as the source of truth.

```bash
git revert <commit-hash>
git push
```

Argo CD detects the reverted configuration and synchronises the application when automatic sync is enabled.

Direct Argo CD rollback requires automated sync to be disabled.

## 11. Sync Waves and Resource Hooks

### Sync Waves

Sync waves control the order in which Kubernetes resources are applied.

```yaml
metadata:
  annotations:
    argocd.argoproj.io/sync-wave: "1"
```

Resources with lower wave numbers are processed before higher wave numbers.

### Resource Hooks

Hooks allow Kubernetes resources to run during different deployment phases.

| Hook | Purpose |
|---|---|
| PreSync | Runs before application synchronisation |
| Sync | Runs during synchronisation |
| PostSync | Runs after successful sync and health checks |
| SyncFail | Runs when synchronisation fails |
| PostDelete | Runs after application resources are deleted |

Common use cases include database migrations, deployment validation and smoke testing.

## 12. Argo CD and CI/CD

Argo CD focuses on Continuous Delivery rather than Continuous Integration.

| Continuous Integration | Continuous Delivery |
|---|---|
| Code compilation | Kubernetes deployment |
| Automated testing | Application synchronisation |
| Container image building | Configuration reconciliation |
| Image publishing | Application health monitoring |

Common CI tools used alongside Argo CD include:

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure Pipelines

## 13. Security Features

Argo CD provides several security mechanisms:

- Role-Based Access Control (RBAC)
- Single Sign-On (SSO)
- TLS encryption
- Repository authentication
- AppProject restrictions
- Kubernetes access controls
- Multi-tenancy
- Deployment auditability

## 14. Application Deployment Patterns

| Pattern | Purpose |
|---|---|
| App of Apps | Manage multiple Applications through a parent Application |
| ApplicationSets | Generate Applications dynamically |
| Multi-cluster | Deploy applications across multiple clusters |
| Multi-environment | Manage development, staging and production |
| Monorepo | Manage multiple applications in one repository |
| Separate GitOps repository | Separate application source code from deployment configurations |

## 15. Production Best Practices

- Maintain Git as the single source of truth.
- Protect production Git branches.
- Use pull requests and deployment reviews.
- Avoid storing secrets directly in Git.
- Use immutable container image tags or digests.
- Configure least-privilege RBAC.
- Separate development and production environments.
- Configure monitoring and notifications.
- Review automatic pruning carefully.
- Maintain backup and disaster recovery strategies.
- Use trusted TLS certificates.
- Avoid unnecessary manual Kubernetes changes.
- Manage Argo CD configuration declaratively.

## 16. Advantages and Limitations

| Advantages | Limitations |
|---|---|
| Automated deployments | Requires Kubernetes knowledge |
| Consistent environments | Requires GitOps knowledge |
| Configuration drift correction | Additional infrastructure overhead |
| Improved deployment visibility | Requires secure configuration |
| Version-controlled deployments | Does not build container images |
| Simplified multi-cluster management | Incorrect Git configurations can cause deployment failures |

## 17. Official Documentation

- [Argo CD Documentation](https://argo-cd.readthedocs.io/en/latest/)
- https://github.com/argoproj/argo-cd
- https://argoproj.github.io/
- [Kubernetes Documentation](https://kubernetes.io/docs/)

---

**Git defines the desired state. Argo CD reconciles the desired state. Kubernetes runs the applications.**