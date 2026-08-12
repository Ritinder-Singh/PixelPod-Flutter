// PixelPod-Flutter CI/CD Pipeline
// Builds and deploys the Flutter app (Android APK + Web) against the
// PixelPod Go backend (github.com/Ritinder-Singh/PixelPod).
//
// Required Jenkins plugins: Email Extension, HTML Publisher
// Required Jenkins credentials:
//   zoho-smtp-creds  — Zoho SMTP username + password
//
// Environment variables (set in Jenkins job):
//   NOTIFY_EMAIL        — recipient email address
//   STAGING_URL         — Flutter web staging URL, e.g. http://192.168.x.x:8011
//   WEB_STAGING_DIR     — host path for web files, default /var/pixelpod/web-staging
//   SERVER_URL_STAGING  — backend API staging URL, e.g. http://192.168.x.x:8010
//   SERVER_URL_PROD     — backend API production URL, e.g. http://192.168.x.x:8000

pipeline {
    agent any

    options {
        buildDiscarder(logRotator(numToKeepStr: '10', artifactNumToKeepStr: '5'))
        timeout(time: 30, unit: 'MINUTES')
    }

    environment {
        FLUTTER_ROOT = "${env.HOME}/flutter"
        GIT_SHA      = sh(returnStdout: true, script: 'git rev-parse --short HEAD').trim()
        STAGING_URL  = "${env.STAGING_URL ?: 'http://localhost:8011'}"
        NOTIFY_EMAIL = "${env.NOTIFY_EMAIL ?: ''}"
        WEB_DIR      = "${env.WEB_STAGING_DIR ?: '/var/pixelpod/web-staging'}"
    }

    stages {

        stage('pub get') {
            steps {
                sh 'flutter pub get'
            }
        }

        stage('analyze') {
            steps {
                sh 'flutter analyze --fatal-warnings'
            }
        }

        stage('tests + coverage') {
            steps {
                sh '''
                    flutter test \
                        test/unit/ \
                        test/widget/ \
                        --coverage \
                        --reporter expanded
                '''
                sh '''
                    if command -v genhtml >/dev/null 2>&1; then
                        genhtml coverage/lcov.info -o coverage/html --quiet
                    fi
                '''
            }
            post {
                always {
                    publishHTML([
                        reportDir:    'coverage/html',
                        reportFiles:  'index.html',
                        reportName:   'Flutter Coverage',
                        keepAll:      true,
                        allowMissing: true,
                    ])
                }
            }
        }

        stage('UI screenshots') {
            steps {
                sh 'flutter test --update-goldens test/screenshots/screenshot_test.dart --reporter expanded'
            }
            post {
                always {
                    archiveArtifacts(
                        artifacts:        'test/screenshots/goldens/*.png',
                        allowEmptyArchive: true,
                        fingerprint:       false,
                    )
                }
            }
        }

        stage('build APK') {
            steps {
                sh '''
                    if [ -n "$SERVER_URL_PROD" ]; then
                        echo "{\\"SERVER_URL\\": \\"$SERVER_URL_PROD\\"}" > config/production.json
                    fi
                    flutter build apk --release --dart-define-from-file=config/production.json
                '''
            }
            post {
                success {
                    archiveArtifacts(
                        artifacts:   'build/app/outputs/flutter-apk/app-release.apk',
                        fingerprint: true,
                    )
                }
            }
        }

        stage('build web (staging)') {
            steps {
                sh '''
                    if [ -n "$SERVER_URL_STAGING" ]; then
                        echo "{\\"SERVER_URL\\": \\"$SERVER_URL_STAGING\\"}" > config/staging.json
                    fi
                    flutter build web --release --dart-define-from-file=config/staging.json
                '''
            }
        }

        stage('deploy web (staging)') {
            when { branch 'main' }
            steps {
                sh """
                    mkdir -p ${WEB_DIR}
                    cp -r build/web/. ${WEB_DIR}/
                """
            }
        }

        stage('health check: staging web') {
            when { branch 'main' }
            steps {
                sh """
                    for i in \$(seq 1 6); do
                        if curl -sf ${STAGING_URL} > /dev/null; then
                            echo "Flutter web staging healthy"
                            exit 0
                        fi
                        sleep 5
                    done
                    echo "Flutter web staging did not respond in 30s"
                    exit 1
                """
            }
        }
    }

    post {
        always {
            script {
                if (!env.NOTIFY_EMAIL) return

                def status      = currentBuild.result ?: 'SUCCESS'
                def statusColor = (status == 'SUCCESS') ? '#27ae60' : '#e74c3c'
                def statusIcon  = (status == 'SUCCESS') ? '✅' : '❌'
                def dartCov     = _extractDartCoverage('coverage/lcov.info')
                def apkUrl      = "${BUILD_URL}artifact/build/app/outputs/flutter-apk/app-release.apk"
                def screenshots = _buildScreenshotHtml()

                withCredentials([usernamePassword(
                    credentialsId: 'zoho-smtp-creds',
                    usernameVariable: 'ZOHO_USER',
                    passwordVariable: 'ZOHO_PASS',
                )]) {
                    emailext(
                        to:                  env.NOTIFY_EMAIL,
                        from:                env.ZOHO_USER,
                        replyTo:             env.NOTIFY_EMAIL,
                        subject:             "[PixelPod-Flutter] ${statusIcon} Build #${BUILD_NUMBER} — ${status} (${GIT_SHA})",
                        mimeType:            'text/html',
                        smtpHost:            'smtp.zoho.com',
                        smtpPort:            '587',
                        useSsl:              false,
                        useStartTls:         true,
                        attachmentsPattern:  'test/screenshots/goldens/*.png',
                        body: """<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<style>
  body { font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', sans-serif; background:#0a0a0a; color:#e0e0e0; margin:0; padding:0; }
  .container { max-width:640px; margin:0 auto; padding:24px; }
  .banner { background:${statusColor}; color:#fff; padding:16px 20px; border-radius:10px; margin-bottom:24px; }
  .banner h1 { margin:0; font-size:20px; }
  .banner p  { margin:4px 0 0; font-size:13px; opacity:0.85; }
  .card { background:#1c1c1e; border-radius:10px; padding:16px 20px; margin-bottom:16px; }
  .card h2 { margin:0 0 12px; font-size:14px; text-transform:uppercase; letter-spacing:0.5px; color:#8a8a8e; }
  .cov { font-size:28px; font-weight:700; color:#FF9500; }
  .btn { display:inline-block; padding:10px 20px; border-radius:8px; text-decoration:none; font-weight:600; font-size:14px; }
  .btn-orange { background:#FF9500; color:#000; }
  .btn-blue { background:#0a84ff; color:#fff; }
  .screenshots img { width:180px; border-radius:6px; margin:4px; border:1px solid #2c2c2e; }
</style>
</head>
<body>
<div class="container">
  <div class="banner">
    <h1>${statusIcon} Build #${BUILD_NUMBER} — ${status}</h1>
    <p>Branch: ${BRANCH_NAME} &nbsp;·&nbsp; Commit: ${GIT_SHA} &nbsp;·&nbsp; ${new Date().format('dd MMM yyyy HH:mm')}</p>
  </div>

  <div class="card">
    <h2>Coverage</h2>
    <span class="cov">${dartCov}</span>
    <span style="font-size:12px;color:#8a8a8e;margin-left:8px;">Flutter / Dart</span>
    <p style="margin-top:12px;margin-bottom:0;">
      <a href="${BUILD_URL}Flutter_20Coverage" style="color:#0a84ff;font-size:13px;">Full report →</a>
    </p>
  </div>

  ${screenshots ? """
  <div class="card">
    <h2>UI Screenshots</h2>
    <div class="screenshots">${screenshots}</div>
  </div>
  """ : ''}

  <div class="card">
    <h2>Downloads &amp; Links</h2>
    <p>
      <a href="${apkUrl}" class="btn btn-orange">⬇ Download APK</a>
      &nbsp;
      <a href="${STAGING_URL}" class="btn btn-blue">🔗 Staging Web</a>
      &nbsp;
      <a href="${BUILD_URL}" style="color:#8a8a8e;font-size:13px;">Pipeline logs</a>
    </p>
  </div>

  <p style="font-size:11px;color:#3a3a3c;text-align:center;margin-top:32px;">
    PixelPod-Flutter CI &nbsp;·&nbsp; <a href="${BUILD_URL}" style="color:#3a3a3c;">Build #${BUILD_NUMBER}</a>
  </p>
</div>
</body>
</html>""",
                    )
                }
            }
        }
    }
}

def _extractDartCoverage(String lcovPath) {
    try {
        def content = readFile(lcovPath)
        int lf = 0, lh = 0
        content.eachLine { line ->
            if (line.startsWith('LF:')) lf += line.substring(3).toInteger()
            if (line.startsWith('LH:')) lh += line.substring(3).toInteger()
        }
        return lf > 0 ? "${((lh / lf) * 100).round()}%" : 'N/A'
    } catch (e) {}
    return 'N/A'
}

def _buildScreenshotHtml() {
    try {
        def goldens = findFiles(glob: 'test/screenshots/goldens/*.png')
        return goldens.collect { f ->
            "<img src='${BUILD_URL}artifact/${f.path}' alt='${f.name.replace('.png','')}' title='${f.name}'>"
        }.join('\n')
    } catch (e) {}
    return ''
}
