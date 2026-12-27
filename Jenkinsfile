
pipeline {
    agent any

    options {
        timestamps()
    }

    environment {
        IMAGE_NAME = 'devops-cicd-app'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Setup Python') {
            steps {
                sh '''
                    python3 --version
                    python3 -m venv .venv
                    .venv/bin/python -m pip install --upgrade pip
                '''
            }
        }

        stage('Install Dependencies') {
            steps {
                sh '''
                    .venv/bin/python -m pip install \
                        -r application/requirements-dev.txt
                '''
            }
        }

        stage('Run Tests') {
            steps {
                sh '''
                    .venv/bin/python -m pytest \
                        application/tests \
                        -v \
                        --junitxml=test-results.xml
                '''
            }
        }
        stage('SonarQube Analysis') {
            steps {
                script {
                    def scannerHome = tool 'SonarScanner'

                    withSonarQubeEnv('SonarQube') {
                        sh """
                            ${scannerHome}/bin/sonar-scanner
                        """
                    }
                }
            }
        }

stage('Quality Gate') {
    steps {
        timeout(time: 5, unit: 'MINUTES') {
            waitForQualityGate abortPipeline: true
        }
    }
}

        stage('Build Docker Image') {
            steps {
                sh '''
                    docker build \
                        -t ${IMAGE_NAME}:${BUILD_NUMBER} \
                        -f docker/Dockerfile .
                '''
            }
        }


stage('Trivy Vulnerability Scan') {
    steps {
        sh '''
            trivy image \
                --scanners vuln \
                --severity HIGH,CRITICAL \
                --exit-code 0 \
                --format json \
                --output trivy-report.json \
                "${IMAGE_NAME}:${BUILD_NUMBER}"
        '''

        archiveArtifacts artifacts: 'trivy-report.json',
                         fingerprint: true
    }
}

        stage('Run Container and Health Check') {
            steps {
                script {
                    env.TEST_CONTAINER = "devops-cicd-test-${env.BUILD_NUMBER}"
                }

                sh '''
                    set -e

                    # Start the container without publishing a host port.
                    docker run -d \
                        --name "$TEST_CONTAINER" \
                        "${IMAGE_NAME}:${BUILD_NUMBER}"

                    echo "Waiting for container health check..."

                    for i in $(seq 1 20); do
                        STATUS=$(docker inspect \
                            --format='{{.State.Health.Status}}' \
                            "$TEST_CONTAINER")

                        echo "Health status: $STATUS"

                        if [ "$STATUS" = "healthy" ]; then
                            echo "Container is healthy!"
                            exit 0
                        fi

                        if [ "$STATUS" = "unhealthy" ]; then
                            echo "Container is unhealthy!"
                            docker logs "$TEST_CONTAINER"
                            exit 1
                        fi

                        sleep 3
                    done

                    echo "Health check timed out!"
                    docker logs "$TEST_CONTAINER"
                    exit 1
                '''
            }
        }
    }

    post {
        always {
            script {
                if (env.TEST_CONTAINER) {
                    sh '''
                        docker rm -f "$TEST_CONTAINER" || true
                    '''
                }
            }

            junit allowEmptyResults: true, testResults: 'test-results.xml'
        }

        success {
            echo 'CI pipeline completed successfully!'
        }

        failure {
            echo 'CI pipeline failed. Check the stage logs.'
        }
    }
}

