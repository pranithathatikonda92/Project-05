pipeline {
    agent any

    options {
        skipDefaultCheckout(true)
        timestamps()
    }

    tools {
        jdk 'JDK21'
        maven 'Maven3'
    }

    environment {
        AWS_REGION = 'ap-south-1'
        ECR_REGISTRY = '750026323300.dkr.ecr.ap-south-1.amazonaws.com'
        ECR_REPOSITORY = 'habit-tracker'
        SONARQUBE_SERVER = 'SonarQube'
        SONAR_PROJECT_KEY = 'habit-tracker'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm

                script {
                    def commitMessage = sh(
                        script: 'git log -1 --pretty=%B',
                        returnStdout: true
                    ).trim()

                    if (commitMessage.contains('[skip ci]')) {
                        env.SKIP_PIPELINE = 'true'
                        echo 'Jenkins deployment commit detected. Skipping CI to prevent a build loop.'
                    } else {
                        env.SKIP_PIPELINE = 'false'
                        env.GIT_SHA_SHORT = sh(
                            script: 'git rev-parse --short=7 HEAD',
                            returnStdout: true
                        ).trim()

                        env.IMAGE_TAG = "${env.BUILD_NUMBER}-${env.GIT_SHA_SHORT}"
                        env.IMAGE_URI = "${env.ECR_REGISTRY}/${env.ECR_REPOSITORY}"

                        echo "Building image: ${env.IMAGE_URI}:${env.IMAGE_TAG}"
                    }
                }
            }
        }

        stage('Build and Test') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh 'mvn clean verify'
            }
            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: 'target/surefire-reports/*.xml'

                    archiveArtifacts artifacts: 'target/*.jar',
                                     fingerprint: true
                }
            }
        }

        stage('SonarQube Analysis') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                withSonarQubeEnv("${SONARQUBE_SERVER}") {
                    withCredentials([string(
                        credentialsId: 'sonarqube-token',
                        variable: 'SONAR_TOKEN'
                    )]) {
                        sh '''
                            mvn sonar:sonar \
                              -Dsonar.projectKey=${SONAR_PROJECT_KEY} \
                              -Dsonar.host.url=${SONAR_HOST_URL} \
                              -Dsonar.token="$SONAR_TOKEN"
                        '''
                    }
                }
            }
        }

        stage('Quality Gate') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                timeout(time: 5, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Docker Build and ECR Push') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                sh '''
                    set -eu

                    aws ecr get-login-password \
                      --region "$AWS_REGION" |
                    docker login \
                      --username AWS \
                      --password-stdin "$ECR_REGISTRY"

                    docker build \
                      --pull \
                      -t "$IMAGE_URI:$IMAGE_TAG" .

                    docker push "$IMAGE_URI:$IMAGE_TAG"
                '''
            }
        }

        stage('Update Helm and Push to GitHub') {
            when {
                expression { env.SKIP_PIPELINE != 'true' }
            }
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'github-token',
                    usernameVariable: 'GITHUB_USER',
                    passwordVariable: 'GITHUB_TOKEN'
                )]) {
                    sh '''
                        set -eu

                        git config user.name "Jenkins CI"
                        git config user.email "jenkins@users.noreply.github.com"

                        sed -i \
                          "s/^  tag: .*/  tag: \\"${IMAGE_TAG}\\"/" \
                          habit-tracker/values.yaml

                        git add habit-tracker/values.yaml

                        if git diff --cached --quiet; then
                            echo "No Helm configuration changes to commit."
                            exit 0
                        fi

                        git commit -m "[skip ci] chore(deploy): update Habit Tracker image to ${IMAGE_TAG}"

                        ASKPASS_FILE="$(mktemp)"

                        cat > "$ASKPASS_FILE" <<'ASKPASS'
#!/bin/sh
case "$1" in
    *Username*) printf '%s\n' "$GITHUB_USER" ;;
    *Password*) printf '%s\n' "$GITHUB_TOKEN" ;;
    *) exit 1 ;;
esac
ASKPASS

                        chmod 700 "$ASKPASS_FILE"

                        trap 'rm -f "$ASKPASS_FILE"' EXIT

                        GIT_ASKPASS="$ASKPASS_FILE" \
                        GIT_TERMINAL_PROMPT=0 \
                        git push origin HEAD:main
                    '''
                }
            }
        }
    }

    post {
        always {
            sh '''
                docker logout "$ECR_REGISTRY" || true
            '''
        }

        success {
            echo 'Habit Tracker CI pipeline completed successfully.'
            echo 'Argo CD will reconcile the Helm change from GitHub.'
        }

        failure {
            echo 'Pipeline failed. Check the Jenkins console output.'
        }
    }
}
