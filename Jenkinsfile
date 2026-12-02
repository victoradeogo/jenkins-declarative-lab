
pipeline {
    agent any
    
    }

    stages {
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'
                checkout scm
            }
        }

   
      
       stage('Environment Check') {
            steps {
                echo 'Checking the build environment...'
                sh 'git --version'
                sh 'java -version'
                sh 'pwd'
                sh 'ls -la'
            }
        }

        stage('Build') {
            steps {
                echo 'this is the build stage'
                
            }
        }
      
        stage('Test') {
        
            steps {
                echo 'This is the test stage'
                
            }
        }

      stage('Package') {
        
            steps {
                echo 'This is the package stage'
            
           
            }

          
stage('Test Credentials') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'demo-app-credentials',
                usernameVariable: 'APP_USER',
                passwordVariable: 'APP_PASSWORD'
            )
        ]) {
            sh '''
                echo "Username is: $APP_USER"
                echo "Password has been retrieved successfully"
            '''
        }
    }
}

        }


    post {
        success {
            echo 'Congratulations! Pipeline completed successfully.'
        }

        failure {
            echo 'Pipeline failed. Check the console output.'
        }

        always {
            echo 'Pipeline execution has finished.'
        }
    }
}
