
pipeline {
    agent any
    
    }

    stages {
       stage('GitHub Authentication Demo') {
         steps {
          withCredentials([
            gitUsernamePassword(
                credentialsId: 'github-pat-practice',
                gitToolName: 'Default'
            )
        ]) {
            sh 'git ls-remote https://github.com/victoradeogo/jenkins-declarative-lab.git HEAD'
           }
         }
       }


        stage('Credentials Demo') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-practice',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            echo "Docker username: ${DOCKER_USER}"
            echo "Docker password is securely retrieved."
            }
          }
        }
        stage('Show Configuration') {
          steps {
           echo "Selected deployment environment: ${params.APP_ENV}"
             }
           }
        stage('Show Environment Variables') {
          steps {
           echo "Application Name: ${env.APP_NAME}"
           echo "Application Version: ${env.APP_VERSION}"
           echo "Build Tool: ${env.BUILD_TOOL}"
             }
           }

       stage('Docker Hub Authentication') {
    steps {
        withCredentials([
            usernamePassword(
                credentialsId: 'dockerhub-practice',
                usernameVariable: 'DOCKER_USER',
                passwordVariable: 'DOCKER_PASS'
            )
        ]) {
            sh '''
                echo "$DOCKER_PASS" | docker login \
                    --username "$DOCKER_USER" \
                    --password-stdin
            '''
               }
             }
          }


        stage('Error Handling Demo') {
          steps {
            script {
              try {
                echo 'Starting operation...'
                error 'Simulated application error!'
                 } catch (err) {
                 echo "Error caught: ${err}"

                  }
             }
            }
          }
        stage('Checkout') {
            steps {
                echo 'Checking out source code...'

            }
        }

   
      
       stage('Environment Check') {
            steps {
                echo 'Building Maven application...'
                sh ''' cd maven-demo
                       mvn clean compile
                        '''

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









          stage('Package') {
                steps {
                 echo 'packaging the application...'
                   sh ''' cd maven-demo
                   mvn package -DskipTests '''

                }
              }

        stage('Deploy to Development') {
          when {
            expression {
            params.APP_ENV == 'development'
           }
        }
          steps {
           echo 'Deploying application to development environment...'
       }
      }
        stage('Deploy to Production') {
            when {
              expression {
              params.APP_ENV == 'production'
             }
          }
        steps {
          echo 'Deploying application to production environment...'
        }
       }
      }

    post{


         always {junit 'maven-demo/target/surefire-reports/TEST-*.xml'

         echo 'End of pipeline'
               }

         success {
             archiveArtifacts artifacts: 'maven-demo/target/*.jar', fingerprint: true
             echo 'congratulations, your pipeline was successful'
        }
         failure{echo 'Your pipeline failed, check your pipeline script'
            }
          unstable {
          echo 'WARNING: Your pipeline is unstable. Please investigate.'
           }

         }

}
