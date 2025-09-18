# Java + Docker + Kubernetes + Jenkins — Hands‑on Starter

A tiny Spring Boot REST API packaged with Docker, deployed to Kubernetes, and automated with Jenkins.

## Prereqs (macOS friendly)
- Java 21 (`brew install openjdk@21`)
- Maven (`brew install maven`)
- Docker Desktop (or Rancher Desktop)
- kubectl (`brew install kubectl`)
- A local cluster (choose one)
  - Minikube: `brew install minikube && minikube start`
  - OR kind: `brew install kind && kind create cluster`
- Docker Hub account for pushing images
- Jenkins (we'll run it in Docker using a custom image with docker + kubectl)

> On Apple Silicon (M1/M2), add `--platform linux/amd64` when building images if needed.

## 1) Run the app locally
```bash
mvn clean package
java -jar target/demo-0.0.1-SNAPSHOT.jar
# open http://localhost:8080 → "Hello from Spring Boot!"
```

## 2) Build & run with Docker
```bash
# Build
docker build -t java-k8s-jenkins-demo:local .
# Run
docker run --rm -p 8080:8080 java-k8s-jenkins-demo:local
```

## 3) Push to Docker Hub
```bash
export DOCKER_USER=your-dockerhub-username
docker login
docker tag java-k8s-jenkins-demo:local docker.io/$DOCKER_USER/java-k8s-jenkins-demo:latest
docker push docker.io/$DOCKER_USER/java-k8s-jenkins-demo:latest
```

## 4) Deploy to Kubernetes
Pick **minikube** for simplicity:
```bash
minikube start
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/configmap.yaml
# IMPORTANT: edit k8s/deployment.yaml and replace
# DOCKERHUB_USERNAME/java-k8s-jenkins-demo:latest
# with your docker hub image, e.g.
# docker.io/yourname/java-k8s-jenkins-demo:latest
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Access the app (NodePort 30080)
minikube service -n demo demo --url
# or
kubectl -n demo port-forward svc/demo 8080:80
# open http://localhost:8080
```

Optional Ingress (requires controller):
```bash
minikube addons enable ingress
kubectl apply -f k8s/ingress.yaml
# then map demo.local to minikube IP or use `minikube tunnel`
```

## 5) Jenkins in Docker (with docker + kubectl inside)
Build Jenkins image:
```bash
cd jenkins
docker build -t jenkins-docker-kubectl .
cd ..
```

Run Jenkins (mount Docker socket + kube config + Maven cache):
```bash
# On macOS, replace /Users/<you> with your absolute home path.
docker run -d --name jenkins   -p 8080:8080 -p 50000:50000   -v jenkins_home:/var/jenkins_home   -v /var/run/docker.sock:/var/run/docker.sock   -v /Users/<you>/.kube:/var/jenkins_home/.kube   -v /Users/<you>/.m2:/var/jenkins_home/.m2   jenkins-docker-kubectl
```

Open `http://localhost:8080` → copy the initial admin password from:
```bash
docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
```

Install recommended plugins and set up:
- **Global Tool Configuration**: add JDK 21 (name: `jdk21`), Maven 3.x (name: `maven3`)
- **Credentials**:
  - `dockerhub-username` (Secret text or UsernamePassword)
  - `dockerhub-password` (Secret text) — used in Jenkinsfile
- **Kubernetes access**: we mounted your kubeconfig into Jenkins home so `kubectl` should work.

Create a Multibranch or Pipeline job pointing to your repo with the included `Jenkinsfile`.

**Pipeline flow**:
1. Build & test with Maven
2. Docker build + push to Docker Hub
3. `kubectl apply` manifests, then update the deployment image with the new tag

## 6) Rolling update
Kubernetes will spin up new Pods with the new image and gracefully terminate old ones (readiness/liveness probes included).

---

### Troubleshooting
- **Apple Silicon**: use `docker build --platform linux/amd64` and set the same when pushing/running in Kubernetes nodes that are amd64.
- **ImagePullBackOff**: ensure the deployment image name matches your pushed image tag and that your cluster can access Docker Hub.
- **Jenkins can't talk to Docker**: confirm the docker socket is mounted and Jenkins user is in `docker` group (our Dockerfile does that).
- **kubectl not configured**: ensure your kubeconfig is mounted to `/var/jenkins_home/.kube/config`.

Happy shipping! 🚀
