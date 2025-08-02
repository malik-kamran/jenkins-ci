// Jenkinsfile
pipeline {
  agent any

  environment {
    IMAGE_NAME = "kamran/mynginx"
  }

  stages {
    stage('Checkout') {
      steps {
        git 'https://your-github-or-local-repo-url'
      }
    }

    stage('Build Docker Image') {
      steps {
        sh 'docker build -t $IMAGE_NAME .'
      }
    }

    stage('Test Container') {
      steps {
        sh 'docker run -d --name test-nginx -p 8080:80 $IMAGE_NAME'
        sh 'sleep 5'
        sh 'curl -f http://localhost:8080 || exit 1'
        sh 'docker rm -f test-nginx'
      }
    }

    stage('Push to Docker Hub') {
      steps {
        withCredentials([usernamePassword(credentialsId: 'dockerhub', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
          sh '''
            echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
            docker push $IMAGE_NAME
          '''
        }
      }
    }
  }
}

