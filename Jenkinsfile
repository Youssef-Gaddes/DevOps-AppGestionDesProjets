pipeline {
    agent any

    parameters {
        string(
            name: 'DOCKERHUB_REPOSITORY',
            defaultValue: 'lazyg08/studentmang-app',
            description: 'Docker Hub repository, e.g. username/studentmang-app'
        )
    }

    environment {
        LOCAL_IMAGE = 'studentmang-app'
        DOCKERHUB_CREDENTIALS_ID = 'dockerhub-credentials'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Build Docker image') {
            steps {
                sh 'docker build -t "$LOCAL_IMAGE" -f backend/Dockerfile backend'
            }
        }

        stage('Push image to Docker Hub') {
            steps {
                script {
                    if (!params.DOCKERHUB_REPOSITORY?.trim()) {
                        error('Set the DOCKERHUB_REPOSITORY parameter to username/studentmang-app.')
                    }
                }
                withCredentials([usernamePassword(
                    credentialsId: "${DOCKERHUB_CREDENTIALS_ID}",
                    usernameVariable: 'DOCKERHUB_USERNAME',
                    passwordVariable: 'DOCKERHUB_PASSWORD'
                )]) {
                    sh '''
                        set +x
                        trap 'docker logout >/dev/null 2>&1 || true' EXIT
                        printf '%s' "$DOCKERHUB_PASSWORD" | docker login --username "$DOCKERHUB_USERNAME" --password-stdin
                        docker tag "$LOCAL_IMAGE" "$DOCKERHUB_REPOSITORY:latest"
                        docker tag "$LOCAL_IMAGE" "$DOCKERHUB_REPOSITORY:$BUILD_NUMBER"
                        docker push "$DOCKERHUB_REPOSITORY:latest"
                        docker push "$DOCKERHUB_REPOSITORY:$BUILD_NUMBER"
                    '''
                }
            }
        }
    }
}
