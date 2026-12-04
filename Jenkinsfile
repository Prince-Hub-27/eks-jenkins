pipeline {
    agent any

    parameters {
        booleanParam(
            name: 'DEPLOY_TO_EKS',
            defaultValue: false,
            description: 'Deploy to EKS only when the cluster and nodes are ready'
        )
    }

    environment {
        AWS_REGION = 'ap-southeast-2'
        AWS_ACCOUNT_ID = '712685518638'
        EKS_CLUSTER = 'eks-jenkins-cluster'
        DEPLOYMENT_NAME = 'dotnet-api'
        CONTAINER_NAME = 'dotnet-api'
        IMAGE_URI = '712685518638.dkr.ecr.ap-southeast-2.amazonaws.com/dotnet-api'
        SONAR_HOST_URL = 'http://10.0.1.170:9000'
        SONAR_PROJECT_KEY = 'eks-jenkins'
        TRIVY_CACHE_DIR = '/var/lib/jenkins/.cache/trivy'
    }

    stages {
        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('SonarQube Analysis and .NET Build') {
            steps {
                withCredentials([
                    string(credentialsId: 'sonarqube-token', variable: 'SONAR_TOKEN')
                ]) {
                    sh '''
                        set -eu

                        docker run --rm \
                          --user "$(id -u):$(id -g)" \
                          -e HOME=/tmp \
                          -e SONAR_TOKEN \
                          -e SONAR_HOST_URL \
                          -e SONAR_PROJECT_KEY \
                          -v "$WORKSPACE:/src" \
                          -w /src \
                          --entrypoint bash \
                          mcr.microsoft.com/dotnet/sdk:10.0 \
                          -lc '
                            set -e
                            dotnet tool install dotnet-sonarscanner \
                              --tool-path /tmp/dotnet-tools
                            export PATH="/tmp/dotnet-tools:$PATH"

                            dotnet sonarscanner begin \
                              /k:"$SONAR_PROJECT_KEY" \
                              /d:sonar.host.url="$SONAR_HOST_URL" \
                              /d:sonar.token="$SONAR_TOKEN"

                            dotnet restore dotnet.csproj
                            dotnet build dotnet.csproj \
                              --configuration Release \
                              --no-restore

                            dotnet sonarscanner end \
                              /d:sonar.token="$SONAR_TOKEN"
                          '
                    '''
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    set -eu
                    mkdir -p "$TRIVY_CACHE_DIR"

                    trivy fs \
                      --cache-dir "$TRIVY_CACHE_DIR" \
                      --scanners vuln,secret \
                      --skip-dirs .git \
                      --skip-dirs .kube \
                      --skip-dirs .trivy-cache \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output trivy-fs.json \
                      .
                '''
            }
        }

        stage('Trivy Configuration Scan') {
            steps {
                sh '''
                    set -eu

                    trivy config \
                      --cache-dir "$TRIVY_CACHE_DIR" \
                      --skip-dirs .git \
                      --skip-dirs .kube \
                      --skip-dirs .trivy-cache \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output trivy-config.json \
                      .
                '''
            }
        }

        stage('Build Docker Image') {
            steps {
                sh '''
                    set -eu
                    docker build -t "$IMAGE_URI:$BUILD_NUMBER" .
                '''
            }
        }

        stage('Trivy Image Scan') {
            steps {
                sh '''
                    set -eu

                    trivy image \
                      --cache-dir "$TRIVY_CACHE_DIR" \
                      --severity HIGH,CRITICAL \
                      --exit-code 1 \
                      --format json \
                      --output trivy-image.json \
                      "$IMAGE_URI:$BUILD_NUMBER"
                '''
            }
        }

        stage('Push to Amazon ECR') {
            steps {
                sh '''
                    set -eu

                    aws ecr get-login-password --region "$AWS_REGION" |
                    docker login --username AWS --password-stdin \
                      "$AWS_ACCOUNT_ID.dkr.ecr.$AWS_REGION.amazonaws.com"

                    docker push "$IMAGE_URI:$BUILD_NUMBER"
                '''
            }
        }

        stage('Deploy to EKS') {
            when {
                expression { params.DEPLOY_TO_EKS }
            }
            steps {
                sh '''
                    set -eu

                    KUBECONFIG_FILE="$WORKSPACE@tmp/kubeconfig"
                    mkdir -p "$WORKSPACE@tmp"

                    trap 'rm -f "$KUBECONFIG_FILE"' EXIT

                    aws eks update-kubeconfig \
                      --region "$AWS_REGION" \
                      --name "$EKS_CLUSTER" \
                      --kubeconfig "$KUBECONFIG_FILE"

                    chmod 600 "$KUBECONFIG_FILE"
                    export KUBECONFIG="$KUBECONFIG_FILE"

                    kubectl get nodes

                    kubectl apply -f deployment.yaml

                    kubectl set image deployment/"$DEPLOYMENT_NAME" \
                      "$CONTAINER_NAME=$IMAGE_URI:$BUILD_NUMBER"

                    kubectl rollout status deployment/"$DEPLOYMENT_NAME" \
                      --timeout=180s

                    kubectl get pods -l app=dotnet-api
                '''
            }
        }
    }

    post {
        always {
            archiveArtifacts(
                artifacts: 'trivy-*.json',
                allowEmptyArchive: true
            )
        }

        cleanup {
            sh '''
                docker image rm "$IMAGE_URI:$BUILD_NUMBER" || true
            '''
        }
    }
}
