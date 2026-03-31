pipeline {
  agent any
  stages {
    stage('Compile') {
      steps {
        echo 'Compiling...'
      }
    }

    stage('Testing') {
      steps {
        echo 'Estoy en testing...'
      }
    }

    stage('Deploy') {
      steps {
        echo 'Deployando'
      }
    }

  }
  environment {
    AUTHOR = 'Albert'
  }
}