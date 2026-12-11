pipeline {
  agent any

  environment {
    REGISTRY = '192.168.0.16:5000'
    IMAGE    = "${REGISTRY}/hello-web:${BUILD_NUMBER}"
  }

  triggers {
    pollSCM('H/2 * * * *')
  }

  stages {
    stage('Build') {
      steps {
        sh 'podman build -t "$IMAGE" .'
      }
    }
    stage('Push') {
      steps {
        sh 'podman push "$IMAGE"'
      }
    }
    stage('Deploy') {
      steps {
        withCredentials([file(credentialsId: 'k8s-kubeconfig', variable: 'KUBECONFIG')]) {
          sh '''
            sed "s|IMAGE_PLACEHOLDER|$IMAGE|" k8s/deployment.yaml | kubectl apply -f -
            kubectl apply -f k8s/service.yaml
            kubectl -n app rollout status deployment/hello-web --timeout=180s
            kubectl -n app get pods -l app=hello-web -o wide
          '''
        }
      }
    }
  }

  post {
    always {
      sh 'podman rmi "$IMAGE" || true'
    }
  }
}
