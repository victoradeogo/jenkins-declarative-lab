@Library('jenkins-shared-library@v1.1.0') _
pipeline{
   agent any
   parameters{
      choice(name: 'APP_DEPLOYMENT',
             choices: ['Testing', 'Development', 'Production'],
             description: 'Select a deployment environment')
              }

   environment{
             APP_NAME = 'jova'
             APP_VERSION = '1.0-SNAPSHOT'
             BUILD_TOOL = 'maven'
               }

   options{skipStagesAfterUnstable()}

   triggers{
         pollSCM('H/2 * * * *')
           }

   stages{
      stage('Configurations'){
         steps{
          echo 'Checking configurations'
          sh '''git --version
                java --version
                mvn --version'''
               }
              }
               
       stage('Parameters'){
           steps{
              echo "Select a deployment infrastructure: ${params.APP_DEPLOYMENT}"
                 }
       }
       stage('environment'){
           steps{
              echo "Application name: ${env.APP_NAME}"
                }
               }

       
stage('Code Inspection') {
    steps {
        ws("${env.WORKSPACE}@code-inspection") {
            checkout scm

            dir('maven-demo') {
                sh '''
                    echo "Checking Maven project structure..."

                    test -f pom.xml
                    test -f src/main/java/com/example/App.java
                    test -f src/test/java/com/example/AppTest.java

                    grep -q "class App" src/main/java/com/example/App.java

                    echo "Code inspection checks passed."
                '''
            }
        }
    }
}

stage('Compilation'){
            steps{
              echo 'Compiling application'
              sh '''cd maven-demo
                    mvn clean compile'''
                  }
                 } 

        
         
stage('Parallel Execution') {
   failFast true
   parallel { 
         
        stage('Unit Testing') {
            steps {
                ws("${env.WORKSPACE}@unit-test") 
               { checkout scm

                    dir('maven-demo') 
                   
                   
                   {
                        sh 'mvn clean test'
                             
                       
                    }
                   stash name: 'unit-test-reports',
                  includes: 'maven-demo/target/surefire-reports/TEST-*.xml'
                }
            }
        }

     stage('Dependency Validation') {
    steps {
        dir('maven-demo') {
            sh 'mvn dependency:tree'
        }
    }
} 
          
    }
}

      stage('Collect Test Reports') {
    steps {
        unstash 'unit-test-reports'
        echo 'JUnit test reports collected successfully.'
    }
}
      
  stage('Build') {
    steps {
        echo 'Packaging the application using Shared Library'

       buildApp('maven-demo')

        sh '''
            cd maven-demo
            sha256sum target/maven-demo-1.0-SNAPSHOT.jar > app-checksum.txt
            cat app-checksum.txt
        '''
    }
}

stage('Build Docker Image') {
    steps {
        echo 'Building Docker image using Shared Library'

        buildDockerImage(
            'maven-demo',
            'victor160/maven-demo',
            '1.0-SNAPSHOT'
        )
    }
}

      


      
      stage('Post-Build Checks') {
    parallel {
        stage('Integration Testing') {
            steps {
                sh '''
                    mkdir -p maven-demo/reports/integration
                    echo "Preparing integration testing..."
                '''
            }
        }

        stage('Security Scanning') {
            steps {
                sh '''
                    mkdir -p maven-demo/reports/security
                    echo "Preparing security scanning..."
                '''
            }
        }
    }
}


stage('Java Matrix Testing') {
    matrix {
        axes {
            axis {
                name 'JAVA_VERSION'
                values '17', '21'
            }
        }

        stages {
            stage('Run Maven Tests') {
                steps {
                    script {
                        def jdkHome = tool(
                            name: "JDK${JAVA_VERSION}",
                            type: 'hudson.model.JDK'
                        )

                        withEnv([
                            "JAVA_HOME=${jdkHome}",
                            "PATH+JAVA=${jdkHome}/bin"
                        ]) {
                            ws("${env.WORKSPACE}@matrix-java-${JAVA_VERSION}") {
                                checkout scm

                                dir('maven-demo') {
                                    sh '''
                                        echo "Testing with:"
                                        java -version
                                        javac -version
                                        mvn -version

                                        mvn clean test
                                    '''
                                }
                            }
                        }
                    }
                }
            }
        }
    }
}

      stage('Run Docker Container') {
    steps {
        echo 'Running application container using Shared Library'

        runDockerContainer(
            'victor160/maven-demo',
            '1.0-SNAPSHOT'
        )
    }
}

    stage('Push Docker Image') {
    steps {
        echo 'Pushing Docker image to Docker Hub using Shared Library'

        pushDockerImage(
            'victor160/maven-demo',
            '1.0-SNAPSHOT',
            'dockerhub-practice'
        )
    }
}  
      
     stage('Deploy to Testing') {
          when {
           expression {
            params.APP_DEPLOYMENT == 'Testing'
          }
         }
          steps {
           
            echo 'Deploying application to Testing infrastructure'

            sh '''
              echo "Checking application artifact..."
              test -f maven-demo/target/maven-demo-1.0-SNAPSHOT.jar
              ls -lh maven-demo/target/maven-demo-1.0-SNAPSHOT.jar
              cd maven-demo
            
              sha256sum -c app-checksum.txt
             '''
}
    }


stage('Deploy to Development') {
    when {
        expression {
            params.APP_DEPLOYMENT == 'Development'
        }
    }
    steps {
        echo 'Deploying application to Development infrastructure'
    }
}

stage('Deploy to Production') {
    when {
        expression {
            params.APP_DEPLOYMENT == 'Production'
        }
    }
    steps {
        echo 'Deploying application to Production infrastructure'
    }
}
   }
           post{
            success{
               archiveArtifacts(artifacts: 'maven-demo/target/*.jar', fingerprint: true)
               echo 'Congratulations, pipeline executed successfully'
                    }
            always{junit 'maven-demo/target/surefire-reports/TEST-*.xml'
                   echo 'End of pipeline'
                    }
            unstable{ echo 'Build unstable, investigate your code'}
        }
   
}

