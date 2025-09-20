# Java + Docker + Kubernetes + Jenkins — Hands-on Starter

A tiny Spring Boot REST API packaged with Docker, deployed to Kubernetes, and automated with Jenkins.

---

## 📦 Prerequisites (macOS friendly)

- Java 21 (`brew install openjdk@21`)
- Maven (`brew install maven`)
- Docker Desktop (or Rancher Desktop)
- kubectl (`brew install kubectl`)
- A local cluster (choose one):
  - Minikube: `brew install minikube && minikube start`
  - OR kind: `brew install kind && kind create cluster`
- Docker Hub account (to push images)
- GitHub account (to host the repo)

---

## 🚀 Run locally

```bash
mvn spring-boot:run
# or build the JAR
mvn clean package
java -jar target/*.jar
```

Open: [http://localhost:8080](http://localhost:8080)

---

## 🐳 Docker

Build & run locally:

```bash
docker build --platform linux/amd64 -t java-k8s-jenkins-demo:local .
docker run --rm -p 8080:8080 java-k8s-jenkins-demo:local
```

---

## ☸️ Kubernetes (Minikube)

1. Start Minikube:
   ```bash
   minikube start
   ```

2. Deploy manifests:
   ```bash
   kubectl apply -f k8s/namespace.yaml
   kubectl apply -f k8s/configmap.yaml
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   ```

3. Access app:
   ```bash
   minikube service -n demo demo --url
   # or
   kubectl -n demo port-forward svc/demo 8080:80
   ```

---

## ⚙️ Jenkins Setup

1. Build Jenkins image (with Docker + kubectl):
   ```bash
   cd jenkins
   docker build -t jenkins-docker-kubectl .
   cd ..
   ```

2. Export kubeconfig with inline certs:
   ```bash
   kubectl config view --minify --flatten --context=minikube > /tmp/kubeconfig-minikube
   MINIKUBE_IP=$(minikube ip)
   sed -i '' -E "s#server: https://127\\.0\\.0\\.1:[0-9]+#server: https://$MINIKUBE_IP:8443#g" /tmp/kubeconfig-minikube
   ```

3. Run Jenkins (connected to Minikube network, with Docker access):
   First, detect the Docker socket group ID from inside a lightweight container:
   ```bash
   SOCK_GID=$(docker run --rm -v /var/run/docker.sock:/var/run/docker.sock alpine sh -c "stat -c '%g' /var/run/docker.sock")
   ```

   Then run Jenkins:
   ```bash
   docker rm -f jenkins
   docker run -d --name jenkins      --network=minikube      --group-add $SOCK_GID      -p 9090:8080 -p 50000:50000      -v jenkins_home:/var/jenkins_home      -v /var/run/docker.sock:/var/run/docker.sock      -v /tmp/kubeconfig-minikube:/var/jenkins_home/.kube/config:ro      -v $HOME/.m2:/var/jenkins_home/.m2      jenkins-docker-kubectl
   ```

   This ensures Jenkins always has permission to use the Docker socket, even after restarts.

4. Get initial password:
   ```bash
   docker exec -it jenkins cat /var/jenkins_home/secrets/initialAdminPassword
   ```

5. Open Jenkins at [http://localhost:9090](http://localhost:9090)  
   - Install suggested plugins  
   - Configure JDK (`jdk21`) & Maven (`maven3`)  
   - Add Docker Hub credentials (`dockerhub-username`, `dockerhub-password`)  

---

## 🔄 Pipeline Flow

1. **Checkout** from GitHub repo  
2. **Build & Unit Test** with Maven  
3. **Docker Build & Push** to Docker Hub  
4. **Deploy** to Minikube with `kubectl apply`  
5. **Verify** rollout:
   ```bash
   kubectl -n demo rollout status deployment demo
   kubectl -n demo get pods
   ```

---

## 🛠️ Troubleshooting

- **OOMKilled in Kubernetes**  
  → Increase pod memory limit in `deployment.yaml` and set JVM options (`JAVA_TOOL_OPTIONS`).

- **Jenkins can’t connect to Kubernetes**  
  → Ensure kubeconfig has embedded certs and Jenkins is run with `--network=minikube`.

- **Docker permission denied in Jenkins**  
  → Use the `--group-add $SOCK_GID` option when running Jenkins (see above).  
    This makes the fix persistent and prevents manual group changes.

---

## ✅ Next Steps

- Run your first Jenkins pipeline build.  
- Verify the Docker image is pushed to Docker Hub.  
- Confirm Kubernetes deploys the new image.  
- Celebrate 🎉
