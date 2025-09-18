pipeline {
  agent any

  environment {
    DOCKERHUB_USERNAME = credentials('dockerhub-username') // string credential
    DOCKERHUB_PASS     = credentials('dockerhub-password') // secret text or username/password (see notes)
    IMAGE_NAME         = "java-k8s-jenkins-demo"
    IMAGE_TAG          = "${env.BUILD_NUMBER}"
    FULL_IMAGE         = "docker.io/${DOCKERHUB_USERNAME}/${IMAGE_NAME}:${IMAGE_TAG}"
  }

  tools {
    jdk 'jdk21'
    maven 'maven3'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
      }
    }

    stage('Build & Unit Test') {
      steps {
        sh 'mvn -v'
        sh 'mvn -B -DskipTests=false clean package'
      }
      post {
        always {
          junit 'target/surefire-reports/*.xml'
        }
      }
    }

    stage('Docker Build') {
      steps {
        sh 'echo "$DOCKERHUB_PASS" | docker login -u "$DOCKERHUB_USERNAME" --password-stdin'
        // Add --platform if on Apple Silicon: --platform linux/amd64
        sh 'docker build -t "$FULL_IMAGE" .'
      }
    }

    stage('Docker Push') {
      steps {
        sh 'docker push "$FULL_IMAGE"'
      }
    }

    stage('Deploy to Kubernetes') {
      steps {
        // set image on deployment and apply manifests
        sh '''
          sed -i "s#DOCKERHUB_USERNAME/java-k8s-jenkins-demo:latest#${FULL_IMAGE}#g" k8s/deployment.yaml
          kubectl apply -f k8s/namespace.yaml
          kubectl apply -f k8s/configmap.yaml
          kubectl apply -f k8s/deployment.yaml
          kubectl apply -f k8s/service.yaml
        '''
      }
    }
  }

  post {
    success {
      echo "Deployed ${FULL_IMAGE} to namespace demo."
    }
  }
}
