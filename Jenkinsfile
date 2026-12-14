
pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10'))
    }

    environment {
        DOCKER_IMAGE = 'mandevsecops/test-repo'

        DOCKER_CREDENTIALS_ID = 'docker-cred'
        GIT_CREDENTIALS_ID = 'github-cred'

        SONAR_SERVER_NAME = 'sonarqube_env'
        SONAR_SCANNER_TOOL = 'sonar-scanner'

        MANIFEST_BRANCH = 'main'
    }

    stages {

        stage('Checkout') {
            steps {
                echo 'Checking out test-repo source code'
                checkout scm
            }
        }

        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool SONAR_SCANNER_TOOL

                    withSonarQubeEnv(SONAR_SERVER_NAME) {
                        sh """
                            ${scannerHome}/bin/sonar-scanner \
                            -Dsonar.projectKey=test-repo-key \
                            -Dsonar.projectName=test-repo \
                            -Dsonar.sources=.
                        """
                    }
                }
            }
        }

        stage('Docker Build') {
            steps {
                sh '''
                    docker build \
                    -t ${DOCKER_IMAGE}:${BUILD_NUMBER} \
                    -t ${DOCKER_IMAGE}:latest .
                '''
            }
        }

        stage('Docker Push') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: DOCKER_CREDENTIALS_ID,
                        usernameVariable: 'DOCKER_USERNAME',
                        passwordVariable: 'DOCKER_PASSWORD'
                    )
                ]) {
                    sh '''
                        echo "$DOCKER_PASSWORD" | docker login \
                        -u "$DOCKER_USERNAME" --password-stdin

                        docker push ${DOCKER_IMAGE}:${BUILD_NUMBER}
                        docker push ${DOCKER_IMAGE}:latest

                        docker logout
                    '''
                }
            }
        }

        stage('Update Kubernetes Manifest') {
            steps {
                sh '''
                    sed -i "s|image:.*|image: ${DOCKER_IMAGE}:${BUILD_NUMBER}|" \
                    manifests/deployment.yaml

                    cat manifests/deployment.yaml
                '''

                sh '''
                    git config user.name "Jenkins"
                    git config user.email "jenkins@example.com"

                    git add manifests/deployment.yaml

                    if ! git diff --cached --quiet; then
                        git commit -m "Update test-repo image to build ${BUILD_NUMBER}"
                    else
                        echo "No manifest changes to commit"
                    fi
                '''

                withCredentials([
                    gitUsernamePassword(
                        credentialsId: GIT_CREDENTIALS_ID,
                        gitToolName: 'Default'
                    )
                ]) {
                    sh 'git push origin HEAD:main'
                }
            }
        }
    }

    post {
        success {
            echo 'test-repo pipeline completed successfully!'
        }

        failure {
            echo 'test-repo pipeline failed. Check the console output.'
        }

        always {
            echo 'Pipeline execution finished.'
        }
    }
}
