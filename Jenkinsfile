pipeline {
    agent any

    environment {
        DOCKERHUB_USER   = 'naceur27'
        BACKEND_IMAGE    = "${DOCKERHUB_USER}/mednaceur_4fintech3_devopsprojet"
        FRONTEND_IMAGE   = "${DOCKERHUB_USER}/mednaceur_4fintech3_devopsprojet-frontend"
        IMAGE_TAG        = "${env.BUILD_NUMBER}"
        SONAR_PROJECT    = '4fintech3_MedNaceurElayech'
    }

    stages {
        stage('Checkout SCM') {
            steps {
                checkout scm
            }
        }

        stage('Build & Test Backend') {
            steps {
                dir('backend') {
                    sh 'chmod +x mvnw && ./mvnw clean test package -Djava.net.preferIPv4Stack=true'
                }
            }
            post {
                always {
                    junit allowEmptyResults: true, testResults: 'backend/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            steps {
                dir('backend') {
                    withSonarQubeEnv('SonarQube') {
                        sh "./mvnw sonar:sonar -Dsonar.projectKey=${SONAR_PROJECT} -Dsonar.projectName=${SONAR_PROJECT} -Dsonar.login=\${SONAR_AUTH_TOKEN} -Djava.net.preferIPv4Stack=true"
                    }
                }
            }
        }

        stage('Build Frontend') {
            steps {
                sh "docker build -t ${FRONTEND_IMAGE}:${IMAGE_TAG} -t ${FRONTEND_IMAGE}:latest ./frontend"
            }
        }

        stage('Docker Build & Push') {
            steps {
                withCredentials([usernamePassword(credentialsId: 'dockerhub-creds', usernameVariable: 'DOCKER_USER', passwordVariable: 'DOCKER_PASS')]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin

                        docker build -t ${BACKEND_IMAGE}:${IMAGE_TAG} -t ${BACKEND_IMAGE}:latest ./backend
                        docker push ${BACKEND_IMAGE}:${IMAGE_TAG}
                        docker push ${BACKEND_IMAGE}:latest

                        docker push ${FRONTEND_IMAGE}:${IMAGE_TAG}
                        docker push ${FRONTEND_IMAGE}:latest
                    '''
                }
            }
        }

        stage('Deploy') {
            steps {
                sh '''
                    docker rm -f gestion-projets-mysql gestion-projets-backend gestion-projets-frontend gestion-projets-prometheus gestion-projets-grafana || true
                    docker compose up -d --build
                '''
                // If deploying to Kubernetes instead of Docker Compose, uncomment:
                // sh 'kubectl apply -f k8s/'
            }
        }
    }

    post {
        success {
            echo "Pipeline succeeded for build #${env.BUILD_NUMBER}"
            // Uncomment after configuring SMTP in Jenkins:
            // mail to: 'your-email@esprit.tn',
            //      subject: "SUCCESS: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //      body: "Build #${env.BUILD_NUMBER} succeeded: ${env.BUILD_URL}"
        }
        failure {
            echo "Pipeline failed for build #${env.BUILD_NUMBER}"
            // Uncomment after configuring SMTP in Jenkins:
            // mail to: 'your-email@esprit.tn',
            //      subject: "FAILURE: ${env.JOB_NAME} #${env.BUILD_NUMBER}",
            //      body: "Build #${env.BUILD_NUMBER} failed: ${env.BUILD_URL}"
        }
    }
}
