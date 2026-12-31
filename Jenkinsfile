pipeline {
    agent any
    tools {
        maven "maven"
        dockerTool 'docker'
    }
    environment {
        DOCKER_REGISTRY = 'https://index.docker.io/v1/'
        // YQ_VERSION = "4.12.0"
        // Define Docker image tag
        // DOCKER_TAG = 'latest'
    }
    stages{
        stage('Build Artifact'){
            steps{
                sh "mvn clean package -DskipTests=true"
                archive 'target/*.jar'
            }

        }
        stage('test'){
            steps{
                sh "mvn test"
                junit 'target/surefire-reports/*.xml'
            }

        }
    //     stage('sonarqube'){
    //         steps{
    //             withSonarQubeEnv('SonarQube'){
    //               sh "mvn clean verify sonar:sonar \
    //                     -Dsonar.projectKey=todo-sample \
    //                     -Dsonar.projectName='todo-sample' \
    //                     -Dsonar.host.url=http://linuxappvm.eastus.cloudapp.azure.com:9000 \
    //                     -Dsonar.token=sqp_a1830fc740c06afc59952d2977170121489ef1b3"
    //             }
    //         }
    //     }
        stage('Docker Build') {
            steps {
                script {
                    // Build Docker image
                    docker.build("smr1234/todo-demo:latest")
                }
            }
        }
         stage('Docker push') {
            steps {
                script {
                    // Push Docker image to registry
                    docker.withRegistry("${DOCKER_REGISTRY}", 'docker') {
                        def dockerImage = docker.image("smr1234/todo-demo:latest")
                        dockerImage.push("${env.BUILD_NUMBER}")
                        dockerImage.push("latest")
                    }
                }
            }
        }
        stage('updating manifest') {
            environment {
                GIT_REPO = "todo-app"
                GIT_USER = "Shashank78351"
            }
            steps {
                withCredentials([usernamePassword(credentialsId: 'Github-app-id', passwordVariable: 'git_password', usernameVariable: 'git_username')]) {
                    sh '''
                        git config user.email "shashankmr170@gmail.com"
                        git config user.name "Shashank78351"
                        sed -i "s+smr1234/todo-demo.*+smr1234/todo-demo:${BUILD_NUMBER}+g" kube/deployment.yml
                        cat kube/deployment.yml
                        git add kube/deployment.yml
                        git status
                        git commit -m "update deployment image to version ${BUILD_NUMBER}" || echo "No changes to commit"
                        git push https://x-access-token:${git_password}@github.com/${GIT_USER}/${GIT_REPO}.git HEAD:main
                    '''
                }
            }
        }
        stage('Deploy to Kubernetes') {
            steps {
                withCredentials([file(credentialsId: 'kubeconfig', variable: 'KUBECONFIG')]) {
                    sh '''
                        kubectl apply -f kube/secret.yml
                        kubectl apply -f kube/deployment.yml
                        kubectl apply -f kube/service.yml
                        kubectl get pods
                        kubectl get svc
                    '''
                }
            }
        }
    }
}
