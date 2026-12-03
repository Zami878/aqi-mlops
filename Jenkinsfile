// Jenkins version of the CI/CD pipeline in .github/workflows/ci.yml.
// GitHub Actions stays the primary pipeline; this runs the same gates on a self-hosted
// Jenkins (deploy/jenkins) and deploys the verified image to a local staging container.
pipeline {
  agent any

  options {
    timestamps()
    disableConcurrentBuilds()
    buildDiscarder(logRotator(numToKeepStr: '20'))
  }

  environment {
    IMAGE      = "aqi-api:jenkins-${env.BUILD_NUMBER}"
    SMOKE      = "aqi-smoke-${env.BUILD_NUMBER}"
    CI_NET     = 'aqi-ci'          // docker network shared with the Jenkins controller
    STAGING    = 'aqi-staging'     // the deployed container
    STAGING_PORT = '18001'
    TRIVY      = 'aquasec/trivy:0.77.0'
  }

  stages {
    stage('Checkout') {
      steps {
        checkout scm
        script { env.GIT_SHA = sh(script: 'git rev-parse HEAD', returnStdout: true).trim() }
      }
    }

    stage('Install') {
      steps {
        sh 'python3 -m venv .venv && .venv/bin/pip install -q -e ".[dev]"'
      }
    }

    stage('Lint + unit tests') {
      steps {
        sh '.venv/bin/ruff check . && .venv/bin/ruff format --check .'
        sh '.venv/bin/pytest -q --junitxml=reports-ci/pytest.xml'
      }
    }

    stage('Quality and security gates') {
      parallel {
        stage('Data validation gate') {
          steps { sh '.venv/bin/python -m aqi.data validate --report reports-ci/validation.json' }
        }
        stage('Model quality gate') {
          steps { sh '.venv/bin/python -m aqi.models leaderboard --check --report reports-ci/leaderboard.json' }
        }
        stage('Static analysis (bandit)') {
          steps { sh '.venv/bin/bandit -r src -f txt -o reports-ci/bandit.txt || (cat reports-ci/bandit.txt; exit 1)' }
        }
        stage('Dependency scan (pip-audit)') {
          steps { sh '.venv/bin/pip-audit --skip-editable | tee reports-ci/pip-audit.txt' }
        }
      }
    }

    stage('Build image') {
      steps {
        sh 'docker build --build-arg GIT_SHA=$GIT_SHA -t $IMAGE .'
      }
    }

    stage('Image scan (Trivy)') {
      steps {
        sh '''
          docker run --rm -v /var/run/docker.sock:/var/run/docker.sock $TRIVY image \
            --scanners vuln --severity HIGH,CRITICAL --ignore-unfixed --exit-code 1 \
            --no-progress $IMAGE | tee reports-ci/trivy.txt
        '''
      }
    }

    stage('Smoke test') {
      steps {
        sh 'docker run -d --name $SMOKE --network $CI_NET $IMAGE'
        sh './deploy/smoke.sh http://$SMOKE:8000 $GIT_SHA'
      }
      post { always { sh 'docker rm -f $SMOKE || true' } }
    }

    stage('Deploy to staging') {
      steps {
        sh '''
          # keep the running image so a failed deploy can be undone
          if docker inspect $STAGING >/dev/null 2>&1; then
            docker tag "$(docker inspect -f '{{.Config.Image}}' $STAGING)" aqi-api:staging-previous
          fi
          docker rm -f $STAGING || true
          docker run -d --name $STAGING --network $CI_NET -p 127.0.0.1:$STAGING_PORT:8000 \
            --restart unless-stopped $IMAGE
          docker tag $IMAGE aqi-api:staging
        '''
      }
    }

    stage('Post-deploy check') {
      steps {
        script {
          def ok = sh(script: './deploy/smoke.sh http://$STAGING:8000 $GIT_SHA', returnStatus: true) == 0
          if (!ok) {
            sh '''
              docker rm -f $STAGING || true
              docker image inspect aqi-api:staging-previous >/dev/null 2>&1 && \
                docker run -d --name $STAGING --network $CI_NET -p 127.0.0.1:$STAGING_PORT:8000 \
                  --restart unless-stopped aqi-api:staging-previous
            '''
            error('Post-deploy smoke test failed: staging rolled back to the previous image')
          }
        }
      }
    }
  }

  post {
    always {
      junit allowEmptyResults: true, testResults: 'reports-ci/pytest.xml'
      archiveArtifacts allowEmptyArchive: true, artifacts: 'reports-ci/*'
    }
  }
}
