// Build the vale RPM in mock for every chroot listed below (in parallel), then sign
// the resulting SRPM and x86_64 RPM and push them to the Nexus yum repository.
//
// Agent requirements: mock, rpmdevtools (spectool), rpm-sign (rpmsign) and curl
// installed, and the Jenkins user in the "mock" group. The Jenkins user's GPG
// keyring must hold the secret key named by GPG_KEY below, usable without a
// passphrase prompt, because the build has no terminal to answer one.
// The rhel-* chroots need the host registered with subscription-manager; the
// centos-stream-* and fedora-* chroots do not.
// Every chroot needs a matching /etc/mock/<chroot>.cfg from mock-core-configs
// and its signing key from distribution-gpg-keys. Fedora releases past EOL are
// moved to /etc/mock/eol/ by mock-core-configs; drop them from CHROOTS then.
//
// RPMs already present in Nexus are skipped rather than re-uploaded, so
// re-running the pipeline for a published version is safe.
//
// Each build uses its own mock build roots (--uniqueext), so builds of
// different branches, or from different Jenkins jobs, can run at the same time.
// mock leaves those per-build bootstrap chroots behind, so each chroot's build
// is followed by a scrub that removes its bootstrap chroot (see SCRUB_CACHE).

// mock chroot -> [platform, repo_name] path segments under the Nexus repo.
def CHROOTS = [
    'rhel-9-x86_64'           : ['rhel', '9'],
    'rhel-10-x86_64'          : ['rhel', '10'],
    'centos-stream-9-x86_64'  : ['centos', '9'],
    'centos-stream-10-x86_64' : ['centos', '10'],
    'fedora-43-x86_64'        : ['fedora', '43'],
    'fedora-44-x86_64'        : ['fedora', '44'],
    'fedora-45-x86_64'        : ['fedora', '45'],
]

def SPEC    = 'vale.spec'
def SOURCES = 'sources'   // spectool downloads Source0 here
def OUT     = 'out'       // mock writes <OUT>/<chroot>/*.rpm and logs here
def GPG_KEY = '530679EE' // GPG key ID that signs the published RPMs

// Dummy mock cache_topdir, used only to remove a build's bootstrap chroot.
// mock --scrub=bootstrap also deletes the bootstrap cache under cache_topdir,
// and the real one (/var/cache/mock/<chroot>-bootstrap) is shared with every
// other build, including ones still running. Scrubbing against this directory
// leaves the real cache alone. mock creates a few empty, root-owned
// directories here, which every build reuses.
// https://github.com/rpm-software-management/mock/issues/519
def SCRUB_CACHE = '/var/tmp/vale-spec-mock-scrub'

def rpm_upload_curl(rpm_file, platform, repo_name) {
    def sub_dir = rpm_file.name.endsWith('.src.rpm') ? 'SRPMS' : 'x86_64'
    def target  = "${env.NEXUS_URL}/repository/${env.NEXUS_REPO}/${platform}/${repo_name}/${sub_dir}/${rpm_file.name}"

    withCredentials([usernamePassword(credentialsId: 'jenkins-nexus-rpm-upload',
                                      usernameVariable: 'NEXUS_USER',
                                      passwordVariable: 'NEXUS_PASSWORD')]) {
        withEnv(["RPM_PATH=${rpm_file.path}", "TARGET_URL=${target}"]) {
            // Single-quoted on purpose: the shell expands the variables, so the
            // password never lands in the Groovy string or the console log.
            //
            // Nexus rejects re-uploads of an existing asset (deployment policy
            // "disable redeploy"), so skip anything that is already published.
            // Rebuilding a version that is already in the repo is a no-op, not
            // a failure; bump the Release in the spec to publish a new build.
            sh '''
                if curl --fail --silent --head --output /dev/null --user "$NEXUS_USER:$NEXUS_PASSWORD" "$TARGET_URL"; then
                    echo "Already published, skipping: $TARGET_URL"
                else
                    curl --fail --silent --show-error --user "$NEXUS_USER:$NEXUS_PASSWORD" --upload-file "$RPM_PATH" "$TARGET_URL"
                fi
            '''
        }
    }
}

pipeline {
    agent { label 'master' }

    options {
        disableConcurrentBuilds()
        buildDiscarder(logRotator(numToKeepStr: '20'))
        timestamps()
    }

    environment {
        NEXUS_URL  = "https://nexus-gls-common.apps.tools-na.prod.nextcle.com"
        NEXUS_REPO = 'curriculum-repos'
    }

    stages {
        stage('Fetch source') {
            steps {
                sh "rm -rf ${SOURCES} ${OUT} && mkdir -p ${SOURCES} ${OUT}"
                sh "spectool -g -C ${SOURCES} ${SPEC}"
            }
        }

        stage('Build') {
            steps {
                script {
                    // One parallel branch per chroot. Mock keeps a separate root,
                    // cache and lock under /var/lib/mock/<chroot>, so distinct
                    // chroots are safe to build concurrently on one host.
                    //
                    // --uniqueext gives every Jenkins build its own copy of each
                    // chroot (/var/lib/mock/<chroot>-<ext>), so a branch build and
                    // a main build, or two jobs watching this repo, never contend
                    // for the same build root ("Build root is locked by another
                    // process", exit 60). The root cache is still shared. mock
                    // removes the build chroot when the build finishes, but not
                    // the bootstrap chroot (/var/lib/mock/<chroot>-bootstrap-<ext>),
                    // which no later build would reuse, so scrub it here.
                    def uniqueext = env.BUILD_TAG.replaceAll(/[^A-Za-z0-9_.-]/, '_')
                    def builds = [:]
                    for (c in CHROOTS.keySet()) {
                        def chroot = c   // fresh binding per closure
                        builds[chroot] = {
                            try {
                                sh "mock -r ${chroot} --uniqueext ${uniqueext} --spec ${SPEC} --sources ${SOURCES} --resultdir ${OUT}/${chroot}"
                            } finally {
                                // Best effort: a failed cleanup must neither fail
                                // the build nor hide the build's own error.
                                def rc = sh(returnStatus: true,
                                            script: "mock -r ${chroot} --uniqueext ${uniqueext} --config-opts=cache_topdir=${SCRUB_CACHE} --scrub=bootstrap")
                                if (rc != 0) {
                                    echo "WARNING: could not remove the ${chroot} bootstrap chroot (mock exit ${rc})"
                                }
                            }
                        }
                    }
                    parallel builds
                }
            }
        }

        // Signing and publishing happen on main only. Branch builds stay
        // unsigned, so the key never signs a package that is not being released.
        stage('Release') {
            when {
                anyOf {
                    branch 'main'                                      // multibranch job
                    expression { env.GIT_BRANCH == 'origin/main' }     // plain pipeline job
                }
            }
            stages {
                stage('Sign') {
                    steps {
                        // Signs in place, so the RPMs archived below are the
                        // same signed files that Publish uploads.
                        sh "rpmsign --addsign --define='_gpg_name ${GPG_KEY}' ${OUT}/*/*.rpm"
                    }
                }

                stage('Publish') {
                    steps {
                        script {
                            for (chroot in CHROOTS.keySet()) {
                                def (platform, repo_name) = CHROOTS[chroot]
                                for (rpm in findFiles(glob: "${OUT}/${chroot}/*.rpm")) {
                                    rpm_upload_curl(rpm, platform, repo_name)
                                }
                            }
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: "${OUT}/*/*.rpm", fingerprint: true, allowEmptyArchive: true
            archiveArtifacts artifacts: "${OUT}/*/*.log", allowEmptyArchive: true
        }
    }
}
