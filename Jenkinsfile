pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        bat 'python -m py_compile app.py test_app.py'
        bat 'echo Jenkins Build stage passed'
      }
    }

    stage('Test') {
      steps {
        bat 'python -c "import test_app; test_app.test_greet(); print(\\"JENKINS UNIT TESTS PASSED\\")"'
      }
    }

    stage('Package') {
      steps {
        bat 'if not exist dist mkdir dist && tar -czf dist/app-jenkins.tar.gz app.py test_app.py'
        archiveArtifacts artifacts: 'dist/app-jenkins.tar.gz', fingerprint: true
      }
    }
  }

  post {
    success {
      echo 'Pipeline completed successfully.'
    }
    failure {
      echo 'Pipeline failed—check stage logs.'
    }
  }
}
