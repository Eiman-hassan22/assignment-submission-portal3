pipeline {
    agent { label '016-linux' }
    options { timestamps(); disableConcurrentBuilds() }
    environment {
        REPORT_RECEIVER_URL = 'http://host.docker.internal:5001/report'
        TEST_EXIT_CODE = '0'
    }
    stages {
        stage('Checkout') { steps { checkout scm } }
        stage('Environment Check') {
            steps { sh 'echo Job: $JOB_NAME; echo Build: $BUILD_NUMBER; echo Agent: $NODE_NAME; echo Workspace: $WORKSPACE; python3 --version' }
        }
        stage('Install Dependencies') {
            steps { sh 'python3 -m venv .venv && .venv/bin/python -m pip install --upgrade pip && .venv/bin/pip install -r requirements.txt' }
        }
        stage('Test') {
            steps {
                script {
                    int result = sh(script: '.venv/bin/python -m pytest -v --json-report --json-report-file=pytest-report.json', returnStatus: true)
                    env.TEST_EXIT_CODE = "${result}"
                    if (result != 0) { echo 'Tests failed; continuing to report and archive.'; currentBuild.result = 'UNSTABLE' }
                }
            }
        }
        stage('Generate Report') { steps { sh '.venv/bin/python make_report.py' } }
        stage('Archive Artifacts') {
            steps { archiveArtifacts artifacts: 'pytest-report.json,test-report.json', allowEmptyArchive: true, fingerprint: true }
        }
        stage('Send Report') { steps { sh '.venv/bin/python send_report.py' } }
        stage('Fail Build if Tests Failed') {
            steps { script { if (env.TEST_EXIT_CODE != '0') { error('Build failed because automated tests failed.') } } }
        }
    }
    post {
        always { archiveArtifacts artifacts: 'pytest-report.json,test-report.json', allowEmptyArchive: true, fingerprint: true }
    }
}
