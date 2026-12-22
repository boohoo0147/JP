pipeline{
  agent any

  environment{
    REGISTRY="localhost:5000"
    IMAGE_NAME="student-demo-app"
  }
  
  stages{
    stage('1.Checkout code'){
      steps{
        checkout scm
      }
    }
    stage('2.Application build and test'){
      steps{
        echo "verifying python syntax"
        bat 'python -m py-compile app.py'
      }
    }
    stage('3.Build and tag Docker Image'){
      steps{
        echo "Building image with tagging build #${BUILD_NAME} and latest..."
        bat "docker build -t ${REGISTRY_NAME}/${IMAGE_NAME}:${BUILD_NUMBER} -t ${REGISTRY_NAME}/${IMAGE_NAME}:latest ."
      }
    }
    stage('4.Push image to registry'){
      steps{
        echo "Pushing versioned and latest tags to local registry"
        bat "docker push ${REGISTRY_NAME}/${IMAGE_NAME:${BUILD_NUMBER}"
        bat "docker push ${REGISTRY_NAME}/${IMAGE_NAME:latest"
      }
      }
      }
      post{
        success{
          echo "Pipeline succeeded! Image ${REGISTRY}/${IMAGE_NAME}:${BUILD_NUMBER} is available locally and in the registry."
        }
      }
    }
