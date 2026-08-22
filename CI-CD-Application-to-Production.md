# CI/CD: How Application Code Reaches Production

> A practical end-to-end explanation of what happens between a developer writing code and a user seeing the application in a browser.

## 1. The complete picture

```text
Developer
   |
   v
Source Code
   |
   v
Git Repository
   |
   v
CI: Jenkins / GitHub Actions / GitLab CI
   |
   +--> Build
   +--> Test
   +--> Security / Quality Scan
   |
   v
Container Image
   |
   v
Container Registry
   |
   v
CD / GitOps: Argo CD / Flux / Jenkins
   |
   v
Kubernetes Deployment
   |
   v
Pod
   |
   v
Container
   |
   v
Application Process
   |
   v
Service / Ingress / Load Balancer
   |
   v
User Browser
   |
   v
Website
```

![CI/CD application flow](images/ci-cd-application-flow.svg)

---

## 2. Developer writes code

An application starts as source-code files.

For example, a Flask backend might contain:

```python
@app.route("/buy")
def buy():
    return "Order placed"
```

The source code is just files until it is built and/or executed in an appropriate runtime environment.

Typical files might include:

| File | Purpose |
|---|---|
| `index.html` | Web page structure |
| `style.css` | Styling |
| `app.py` | Backend application logic |
| `requirements.txt` | Python dependencies |

---

## 3. Git stores the source code

The developer commits and pushes the change:

```bash
git add .
git commit -m "Added payment feature"
git push origin main
```

Git repositories can be hosted on platforms such as GitHub, GitLab, or Bitbucket.

The important point is that Git stores the **source code/version history**. It does not itself run the production application.

---

## 4. Continuous Integration (CI)

### What is CI?

**CI = Continuous Integration.**

CI is primarily about automatically validating and building changes when developers integrate code into a shared repository.

A common flow is:

```text
Developer Push
      |
      v
Git Repository
      |
      v
Webhook / Trigger
      |
      v
Jenkins
```

### Examples of CI tools

- Jenkins
- GitHub Actions
- GitLab CI/CD
- Azure Pipelines
- CircleCI

Jenkins is therefore not the only CI tool, but it is one of the most widely used.

---

## 5. What Jenkins actually does

A typical Jenkins pipeline can look like this:

```text
Checkout Code
      |
      v
Install Dependencies
      |
      v
Build / Compile
      |
      v
Run Unit Tests
      |
      v
Security / Quality Scans
      |
      v
Create Artifact / Container Image
      |
      v
Push Image to Registry
```

### 5.1 Checkout

Jenkins obtains the source code from the Git repository.

Conceptually:

```bash
git clone <repository>
```

### 5.2 Build

The command depends on the technology.

Java:

```bash
mvn clean package
```

Node.js:

```bash
npm install
npm run build
```

Python often involves installing dependencies and packaging the application rather than compiling it in the same way as Java.

### 5.3 Test

Examples:

```bash
pytest
```

or:

```bash
npm test
```

If tests fail, the pipeline can stop and prevent the release from progressing.

### 5.4 Security and quality scanning

Common tools include:

- Trivy — container/filesystem vulnerability scanning
- Snyk — dependency/code/container security
- SonarQube — code quality and static analysis

Exactly which checks run depends on the organization's pipeline.

---

## 6. Build artifacts

A build may produce an artifact such as:

| Technology | Example artifact |
|---|---|
| Java | `.jar` |
| Node.js | `dist/` |
| Go | Binary |
| Python | Application/package files |

For Kubernetes-based deployments, applications are commonly packaged into **container images**.

---

## 7. Docker creates a container image

Example Dockerfile:

```dockerfile
FROM python:3.12

COPY . /app

RUN pip install -r requirements.txt

CMD ["python", "app.py"]
```

Build the image:

```bash
docker build -t ecommerce:v1 .
```

A container image packages the application together with the runtime and dependencies needed to run it.

### Image vs Container

This distinction is extremely important:

| Image | Container |
|---|---|
| Package / template | Running instance |
| Stored as an image | Created from an image |
| Not itself a running process | Runs application processes |

Conceptually:

```text
Docker Image
     |
     v
docker run / container runtime
     |
     v
Running Container
```

One image can be used to create many containers.

---

## 8. Push the image to a container registry

The CI pipeline can push the image:

```bash
docker push company/ecommerce:v1
```

Examples of container registries:

- Docker Hub
- Amazon Elastic Container Registry (ECR)
- Azure Container Registry (ACR)
- Google Artifact Registry

The registry stores container images so deployment systems and Kubernetes nodes can retrieve them.

---

## 9. Continuous Delivery / Continuous Deployment (CD)

**CD** can mean **Continuous Delivery** or **Continuous Deployment**, depending on the organization's process.

### Continuous Delivery

The software is automatically built, tested, and prepared for release. A human approval may still be required before production.

### Continuous Deployment

A successful pipeline can automatically deploy the new version to the target environment, including production.

### Examples of CD / deployment tools

- Argo CD
- Flux CD
- Spinnaker
- Jenkins
- GitHub Actions
- GitLab CI/CD

---

## 10. What does CD actually deploy?

In a Kubernetes environment, the deployment system normally does **not** send raw source code directly to a Pod.

Instead, Kubernetes is told which **container image** should run.

For example:

```yaml
apiVersion: apps/v1
kind: Deployment

spec:
  replicas: 3

  template:
    spec:
      containers:
        - image: company/ecommerce:v1
```

The image contains the application code and its required runtime/dependencies.

---

## 11. Kubernetes pulls the image

The basic flow is:

```text
Container Registry
       |
       v
Kubernetes Node
       |
       v
Container Runtime
       |
       v
Container
       |
       v
Pod
```

The node's container runtime pulls the image from the registry and creates the running container.

### Important clarification

Kubernetes normally does **not** take the developer's source code and turn it into a container itself.

The usual flow is:

```text
Source Code
    |
    v
CI Build / Docker Build
    |
    v
Container Image
    |
    v
Registry
    |
    v
Kubernetes
    |
    v
Running Container
```

---

## 12. What is a Pod?

A **Pod** is Kubernetes' basic unit for running containers.

A Pod can contain one or more containers. A common application deployment uses one main application container per Pod.

For example:

```text
Deployment
   |
   +---- Pod 1 ---- Container ---- ecommerce:v1
   |
   +---- Pod 2 ---- Container ---- ecommerce:v1
   |
   +---- Pod 3 ---- Container ---- ecommerce:v1
```

The Deployment manages the desired number of replicas and coordinates updates/replacements.

---

## 13. How does the application become visible on a website?

Running Pods alone are not the complete networking setup.

Kubernetes commonly uses:

- **Service** — provides a stable way to reach a set of Pods.
- **Ingress** — provides HTTP/HTTPS routing into the cluster when an ingress controller is installed.
- **Load Balancer** — can expose services externally, depending on the environment.
- **DNS** — maps a human-readable hostname to an appropriate endpoint.

A simplified request path is:

```text
User Browser
     |
     v
DNS
     |
     v
Load Balancer / Ingress
     |
     v
Kubernetes Service
     |
     v
Pod
     |
     v
Container
     |
     v
Application Process
     |
     v
HTTP Response
     |
     v
Browser renders the page
```

![How a browser reaches a Kubernetes application](images/browser-to-kubernetes.svg)

### What does the browser receive?

Depending on the application, the browser can receive:

- HTML
- CSS
- JavaScript
- JSON/API responses
- Images
- Fonts
- Other static assets

The browser processes those responses and renders the final webpage.

---

## 14. Complete example: developer changes a website

Suppose the current application displays a blue button and a developer changes it to green.

### Before

```text
ecommerce:v1
```

The production Kubernetes Pods are running version `v1`.

### Developer pushes code

```bash
git add .
git commit -m "Change button color"
git push origin main
```

### Jenkins pipeline

```text
Checkout       OK
Build          OK
Tests          OK
Security Scan  OK
Docker Build   OK
Push Image     OK
```

A new image is produced:

```text
ecommerce:v2
```

### CD updates the desired deployment

The Kubernetes configuration is changed to:

```yaml
image: company/ecommerce:v2
```

### Kubernetes performs the rollout

Conceptually:

```text
Before:
Pod A -> v1
Pod B -> v1
Pod C -> v1

During rollout:
Pod A -> v1
Pod B -> v1
Pod C -> v1
Pod D -> v2

After successful rollout:
Pod D -> v2
Pod E -> v2
Pod F -> v2
```

The exact behavior depends on the Kubernetes Deployment strategy and configuration.

The user eventually receives the application response from a `v2` Pod and sees the green button.

---

## 15. CI vs CD

| CI | CD |
|---|---|
| Continuous Integration | Continuous Delivery / Deployment |
| Validates source changes | Delivers/deploys a release |
| Builds and tests | Updates the target environment |
| Can perform security/quality checks | Can perform rollout and deployment verification |
| Often produces artifacts/images | Uses artifacts/images/manifests |

---

## 16. Where the major DevOps tools fit

| Stage | Purpose | Example tools |
|---|---|---|
| Source Control | Store source code | GitHub, GitLab, Bitbucket |
| CI | Build, test, validate | Jenkins, GitHub Actions, GitLab CI |
| Build | Compile/package application | Maven, Gradle, npm |
| Containerization | Package application into image | Docker, Podman, Buildah |
| Registry | Store container images | Docker Hub, ECR, ACR, Artifact Registry |
| CD / Deployment | Deliver application | Argo CD, Flux, Spinnaker, Jenkins |
| Orchestration | Run/manage containers | Kubernetes, OpenShift |
| Exposure | Route traffic to workloads | Service, Ingress, Load Balancer |

---

## 17. The most important mental model

Remember this sequence:

```text
Developer
   |
   v
Source Code
   |
   v
Git Repository
   |
   v
CI: Build + Test + Scan
   |
   v
Container Image
   |
   v
Container Registry
   |
   v
CD / GitOps
   |
   v
Kubernetes Deployment
   |
   v
Pod
   |
   v
Container
   |
   v
Application Process
   |
   v
Service / Ingress / Load Balancer
   |
   v
User Browser
   |
   v
Website
```

## Key takeaway

> **Developers write source code. CI systems such as Jenkins build and validate it. Container tooling packages the application into an image. The image is stored in a registry. Kubernetes runs containers created from that image inside Pods. Kubernetes Services and Ingress/load-balancing mechanisms provide network access to the workload, allowing a user's browser to receive and render the application.**

---

## Quick revision

**Code** → files written by developers

**Git** → stores/version-controls source code

**CI** → automatically builds, tests, and validates changes

**Artifact** → output of a build

**Docker Image** → packaged application/runtime/dependencies

**Registry** → stores container images

**Container** → running instance created from an image

**Pod** → Kubernetes unit that runs one or more containers

**Deployment** → Kubernetes object that manages desired replicas and rollout

**Service** → stable network endpoint for Pods

**Ingress** → HTTP/HTTPS routing into Kubernetes

**CD** → delivers/deploys the release to an environment

**Browser** → receives HTTP responses and renders the application
