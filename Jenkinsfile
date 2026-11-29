
pipeline {
    agent any

    options {
        timestamps()
        timeout(time: 45, unit: 'MINUTES')
        disableConcurrentBuilds()
        skipDefaultCheckout(true)
    }

    tools {
        jdk 'jdk21'
    }

    parameters {
        booleanParam(
            name: 'RUN_SONARQUBE',
            defaultValue: true,
            description: 'Disable only for isolated Nexus lab testing'
        )
    }

    environment {
        SONAR_PROJECT_KEY = 'spring-petclinic-rest'
        NEXUS_URL = 'http://127.0.0.1:8081'
    }

    stages {

        stage('Checkout') {
            steps {
                checkout scm
            }
        }

        stage('Validate Environment') {
            steps {
                sh '''
                    set -e
                    java -version
                    ./mvnw -version
                    trivy --version
                '''
            }
        }

        stage('Build and Unit Test') {
            steps {
                sh './mvnw -B clean verify'
            }

            post {
                always {
                    junit allowEmptyResults: true,
                          testResults: '**/target/surefire-reports/*.xml'
                }
            }
        }

        stage('SonarQube Analysis') {
            when {
                expression {
                    params.RUN_SONARQUBE
                }
            }

            steps {
                withSonarQubeEnv('SonarQube') {
                    sh '''
                        ./mvnw -B \
                        org.sonarsource.scanner.maven:sonar-maven-plugin:5.2.0.4988:sonar \
                        -Dsonar.projectKey=${SONAR_PROJECT_KEY}
                    '''
                }
            }
        }

        stage('Quality Gate') {
            when {
                expression {
                    params.RUN_SONARQUBE
                }
            }

            steps {
                timeout(time: 10, unit: 'MINUTES') {
                    waitForQualityGate abortPipeline: true
                }
            }
        }

        stage('Trivy Filesystem Scan') {
            steps {
                sh '''
                    mkdir -p target/security-reports

                    trivy fs \
                      --scanners vuln,secret,misconfig \
                      --severity HIGH,CRITICAL \
                      --format json \
                      --output target/security-reports/trivy-report.json \
                      --exit-code 0 \
                      --skip-dirs .git \
                      --skip-dirs target \
                      .
                '''
            }

            post {
                always {
                    archiveArtifacts(
                        artifacts: 'target/security-reports/trivy-report.json',
                        allowEmptyArchive: true
                    )
                }
            }
        }

        stage('Validate Nexus Connectivity') {
            steps {
                sh '''
                    curl --fail --silent --show-error \
                    ${NEXUS_URL}/service/rest/v1/status
                '''
            }
        }

        stage('Publish Artifact to Nexus') {
            steps {
                withCredentials([
                    usernamePassword(
                        credentialsId: 'nexus-credentials',
                        usernameVariable: 'NEXUS_USERNAME',
                        passwordVariable: 'NEXUS_PASSWORD'
                    )
                ]) {
                    sh '''
                        set +x
                        set -e

                        VERSION=$(./mvnw -q \
                          help:evaluate \
                          -Dexpression=project.version \
                          -DforceStdout)

                        ARTIFACT_ID=$(./mvnw -q \
                          help:evaluate \
                          -Dexpression=project.artifactId \
                          -DforceStdout)

                        JAR_FILE="target/${ARTIFACT_ID}-${VERSION}.jar"

                        test -f "$JAR_FILE"

                        case "$VERSION" in
                            *-SNAPSHOT)
                                REPO="maven-snapshots"
                                REPO_ID="nexus-snapshots"
                                ;;
                            *)
                                echo "Release publishing is disabled in this lab."
                                exit 1
                                ;;
                        esac

                        ./mvnw -B \
                          -s .mvn/settings.xml \
                          org.apache.maven.plugins:maven-deploy-plugin:3.1.4:deploy-file \
                          -Dfile="$JAR_FILE" \
                          -DpomFile=pom.xml \
                          -DrepositoryId="$REPO_ID" \
                          -Durl="${NEXUS_URL}/repository/${REPO}/"

                        echo "Artifact published successfully"
                    '''
                }
            }
        }

        stage('Archive Artifact') {
            steps {
                archiveArtifacts(
                    artifacts: 'target/*.jar',
                    fingerprint: true
                )
            }
        }
    }

    post {

        success {
            echo 'Pipeline completed successfully.'
            echo 'Artifact published to Nexus.'
        }

        failure {
            echo 'Pipeline failed. Check console output.'
        }

        always {
            cleanWs()
        }
    }
}

