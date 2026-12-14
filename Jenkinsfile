pipeline {
  agent any

  stages {
    stage('Build') {
      steps {
        sh 'python3 -m py_compile app.py test_app.py'
        sh 'echo Jenkins Build stage passed'
      }
    }

    stage('Test') {
      steps {
        sh 'python3 -c "import test_app; test_app.test_greet(); print(\\"JENKINS UNIT TESTS PASSED\\")"'
      }
    }

    stage('Package') {
      steps {
        sh 'if not exist dist mkdir dist && tar -czf dist/app-jenkins.tar.gz app.py test_app.py'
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
