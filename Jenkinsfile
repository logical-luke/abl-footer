import hudson.plugins.git.GitSCM

List<String> statusTarget() {
    def jobScm = scm
    if (!env.BRANCH_NAME || !(jobScm instanceof GitSCM) || jobScm.userRemoteConfigs.size() != 1) {
        error('Cannot resolve the CI status target: expected a multibranch Git job with one remote')
    }
    def match = jobScm.userRemoteConfigs[0].url =~ /\Ahttps:\/\/github\.com\/(logical-luke)\/([A-Za-z0-9_.-]+?)(?:\.git)?\z/
    if (!match.matches()) {
        error('Cannot resolve the CI status target: expected a logical-luke repository on github.com')
    }
    return [match.group(1), match.group(2)]
}

void report(List<String> target, String status, String description) {
    def notification = [
            credentialsId: 'abl-ci-github', account: target[0], repo: target[1],
            targetUrl: env.BUILD_URL, context: 'CI', status: status, description: description,
    ]
    // On a pull request the step posts to the head commit. GIT_COMMIT can be a merge commit GitHub does not have.
    if (!env.CHANGE_ID) {
        notification.sha = env.GIT_COMMIT
    }
    githubNotify(notification)
}

pipeline {
    agent { label 'linux && docker' }

    options {
        timeout(time: 10, unit: 'MINUTES')
        disableConcurrentBuilds(abortPrevious: env.BRANCH_NAME != 'main')
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timestamps()
    }

    stages {
        stage('CI') {
            when {
                expression { env.CHANGE_ID || env.BRANCH_NAME == 'main' }
            }
            steps {
                script {
                    def target = statusTarget()
                    report(target, 'PENDING', 'Running on abl-ci')
                    try {
                        sh '''{
                            echo "tested_commit=$(git rev-parse HEAD)"
                            echo "tested_tree=$(git rev-parse 'HEAD^{tree}')"
                            echo "tested_parents=$(git log -1 --format=%P)"
                            echo "change_id=${CHANGE_ID:-}"
                            echo "change_target=${CHANGE_TARGET:-}"
                            echo "build=$BUILD_TAG $BUILD_URL"
                            echo "status_context=CI"
                            echo "status_app=appsbyluke-ci (abl-ci-github)"
                        } > ci-build-record.txt'''
                        archiveArtifacts artifacts: 'ci-build-record.txt'
                        sh 'docker run --rm --init --user "$(id -u):$(id -g)" -e HOME=/tmp -v "$WORKSPACE:/work:ro" -w /work node:22 npm test'
                    } catch (err) {
                        report(target, 'FAILURE', 'Failed, see the build log')
                        throw err
                    }
                    report(target, 'SUCCESS', 'Passed on abl-ci')
                }
            }
        }
    }
}
