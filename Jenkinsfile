pipeline {
  agent any
  stages {
    stage('Plan') {
      steps {
        echo 'Plan for the Pipeline'
      }
    }

    stage('Code') {
      steps {
        echo 'For developing application'
      }
    }

    stage('Build') {
      parallel {
        stage('Build') {
          steps {
            echo 'To build the code'
          }
        }

        stage('Test') {
          steps {
            echo 'To test the code'
          }
        }

        stage('Release') {
          steps {
            echo 'App should be moved to release'
          }
        }

        stage('Deploy') {
          steps {
            echo 'To deploy Application'
          }
        }

        stage('Operate') {
          steps {
            echo 'To operate the app'
          }
        }

      }
    }

  }
}