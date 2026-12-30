pipeline {
    agent any
    parameters {
        // Mặc định false để test nhanh luồng SCA (BDBA + BDSC); tích true khi muốn chạy full cả Coverity SAST
        booleanParam(name: 'FORCE_COVERITY', defaultValue: false, description: 'Tích vào đây nếu muốn chạy quét Coverity Full Scan')
    }
    tools {
        jdk 'JDK 25'
        maven 'Maven3.9.11'
    }

    environment {
        PROD_PORT           = "8099"
        WOLF_PROD_PORT      = "9092"
        COMMON_VERSION      = "Build-${env.BUILD_NUMBER}"
        JENKINS_NODE_COOKIE = "dontKillMe"
        TZ                  = "Asia/Ho_Chi_Minh"

        // --- CẤU HÌNH BLACK DUCK ON-PREM ---
        BLACKDUCK_URL       = "https://192.168.12.204"
        BD_PROJECT_NAME     = "webgoat-project"
        BD_CONTAINER_PROJ   = "webgoat-container-project"
        DETECT_JAR          = "/home/ubuntu/detect-airgap/detect-12.1.0.jar"
        DETECT_AIRGAP_PATH  = "/home/ubuntu/detect-airgap"

        // --- CẤU HÌNH COVERITY SAST ---
        COV_BIN             = "/home/ubuntu/cov-analysis-linux64-2026.9.0/bin"
        COV_URL             = "http://192.168.12.190:8081"
        COV_STREAM          = "webgoat-stream"
        COV_PROJECT_NAME    = "webgoat-v1-project"
        COV_VIEW_ID         = "10020"
    }

    stages {
        stage('1. Build Application') {
            steps {
                script {
                    echo "[Build] Compiling latest WebGoat..."
                    sh "chmod +x mvnw"
                    sh "./mvnw clean package -DskipTests -Dmaven.test.skip=true -DskipITs -Dprocess.skip=true"

                    env.WEBGOAT_JAR = sh(script: 'find . -type f -name "webgoat-*.jar" | grep -v "original" | grep -v "webwolf" | grep -v "deploy_prod" | head -n 1', returnStdout: true).trim()
                    if (!env.WEBGOAT_JAR) error "❌ ERROR: No compiled JAR file found!"
                    echo "✅ Found JAR for Pipeline: ${env.WEBGOAT_JAR}"
                }
            }
        }

        stage('2. Black Duck SCA & Binary Analysis (BDBA)') {
            steps {
                script {
                    echo "[SCA & BDBA] Running Open Source, Signature, and Binary Analysis..."
                    withCredentials([string(credentialsId: 'blackduck-sca-token', variable: 'BLACKDUCK_API_TOKEN')]) {
                        sh """
                            java -jar "${DETECT_JAR}" \\
                                --blackduck.url="${BLACKDUCK_URL}" \\
                                --blackduck.api.token="\$BLACKDUCK_API_TOKEN" \\
                                --blackduck.trust.cert=true \\
                                --detect.project.name="${BD_PROJECT_NAME}" \\
                                --detect.project.version.name="${COMMON_VERSION}" \\
                                --detect.binary.scan.file.path="${env.WEBGOAT_JAR}" \\
                                --detect.tools=DETECTOR,SIGNATURE_SCAN,BINARY_SCAN \\
                                --detect.wait.for.results=true \\
                                --detect.policy.check.fail.on.severities=NONE \\
                                --detect.air.gap.mode=true \\
                                --detect.air.gap.path="${DETECT_AIRGAP_PATH}"
                        """
                    }
                }
            }
        }

        stage('3. Build Docker Image') {
            steps {
                script {
                    echo "[Docker] Building Docker Image..."
                    sh """
                        echo "FROM eclipse-temurin:17-jre-alpine" > Dockerfile
                        echo "COPY ${env.WEBGOAT_JAR} /app/webgoat.jar" >> Dockerfile
                        echo "EXPOSE 8080" >> Dockerfile
                        echo "ENTRYPOINT [\\"java\\", \\"-jar\\", \\"/app/webgoat.jar\\"]" >> Dockerfile

                        docker build -t webgoat-docker-demo:latest .
                    """
                    sh "rm -f Dockerfile"
                }
            }
        }

        stage('3b. Black Duck Container Scan (BDSC)') {
            steps {
                script {
                    echo "[BDSC] Exporting and scanning Docker image..."
                    try {
                        sh "docker save -o \"${WORKSPACE}/webgoat-docker-demo.tar\" webgoat-docker-demo:latest"

                        withCredentials([string(credentialsId: 'blackduck-sca-token', variable: 'BLACKDUCK_API_TOKEN')]) {
                            sh """
                                java -jar "${DETECT_JAR}" \\
                                    --blackduck.url="${BLACKDUCK_URL}" \\
                                    --blackduck.api.token="\$BLACKDUCK_API_TOKEN" \\
                                    --blackduck.trust.cert=true \\
                                    --detect.project.name="${BD_CONTAINER_PROJ}" \\
                                    --detect.project.version.name="${COMMON_VERSION}" \\
                                    --detect.tools=CONTAINER_SCAN \\
                                    --detect.container.scan.file.path="${WORKSPACE}/webgoat-docker-demo.tar" \\
                                    --detect.wait.for.results=true \\
                                    --detect.policy.check.fail.on.severities=NONE \\
                                    --detect.air.gap.mode=true \\
                                    --detect.air.gap.path="${DETECT_AIRGAP_PATH}"
                            """
                        }
                    } finally {
                        sh "rm -f \"${WORKSPACE}/webgoat-docker-demo.tar\""
                    }
                }
            }
        }

        stage('3c. Black Duck Component-level Crypto Inventory') {
            steps {
                script {
                    echo "[SCA Inventory] Extracting cryptographic libraries & CVE/Policy status from Black Duck BOM..."
                    withCredentials([string(credentialsId: 'blackduck-sca-token', variable: 'BLACKDUCK_API_TOKEN')]) {
                        sh '''
                            set -e
                            rm -rf sca-reports
                            mkdir -p sca-reports
                            sleep 10

                            BEARER_TOKEN=$(curl -s -k -X POST "${BLACKDUCK_URL}/api/tokens/authenticate" -H "Authorization: token ${BLACKDUCK_API_TOKEN}" -H "Accept: application/vnd.blackducksoftware.user-4+json" | jq -r '.bearerToken // empty')
                            if [ -z "$BEARER_TOKEN" ]; then
                                echo "⚠️ Không lấy được Bearer Token từ Black Duck API (kiểm tra quyền của API token)."
                                exit 0
                            fi

                            echo "project,component_name,version,match_types,policy_status,critical_cves,high_cves" > sca-reports/sca_crypto_inventory.csv
                            : > sca-reports/sca_crypto_inventory.txt

                            CRYPTO_REGEX="openssl|libcrypto|libssl|bouncycastle|bcprov|bcpkix|crypt|cipher|jjwt|jsonwebtoken|jwt|jose|nimbus|tls|ssl|gnutls|wolfssl|mbedtls|libsodium|argon2|scrypt|bcrypt|pkcs|x509|gpg|pgp|openssh|jsch|conscrypt|tink"

                            for PROJ in "$BD_PROJECT_NAME" "$BD_CONTAINER_PROJ"; do
                                echo "================ Project: ${PROJ} (${COMMON_VERSION}) ================" | tee -a sca-reports/sca_crypto_inventory.txt

                                PROJ_URL=$(curl -s -k -G "${BLACKDUCK_URL}/api/projects" --data-urlencode "q=name:${PROJ}" -H "Authorization: Bearer ${BEARER_TOKEN}" -H "Accept: application/vnd.blackducksoftware.project-detail-4+json" | jq -r --arg name "$PROJ" '(.items // [])[] | select(.name == $name) | ._meta.href' | head -n 1)
                                if [ -z "$PROJ_URL" ]; then
                                    echo "⚠️ Không tìm thấy project ${PROJ} trên Black Duck." | tee -a sca-reports/sca_crypto_inventory.txt
                                    continue
                                fi

                                VER_URL=$(curl -s -k -G "${PROJ_URL}/versions" --data-urlencode "q=versionName:${COMMON_VERSION}" -H "Authorization: Bearer ${BEARER_TOKEN}" -H "Accept: application/vnd.blackducksoftware.project-detail-5+json" | jq -r --arg ver "$COMMON_VERSION" '(.items // [])[] | select(.versionName == $ver) | ._meta.href' | head -n 1)
                                if [ -z "$VER_URL" ]; then
                                    echo "⚠️ Không tìm thấy version ${COMMON_VERSION} trong ${PROJ}." | tee -a sca-reports/sca_crypto_inventory.txt
                                    continue
                                fi

                                BOM_FILE="sca-reports/bom_${PROJ}.json"
                                curl -s -k "${VER_URL}/components?limit=1000" -H "Authorization: Bearer ${BEARER_TOKEN}" -H "Accept: application/vnd.blackducksoftware.bill-of-materials-6+json" > "$BOM_FILE"

                                TOTAL_COMPS=$(jq '(.items // []) | length' "$BOM_FILE")
                                POLICY_STATUS=$(curl -s -k "${VER_URL}/policy-status" -H "Authorization: Bearer ${BEARER_TOKEN}" -H "Accept: application/vnd.blackducksoftware.bill-of-materials-6+json" | jq -r '.overallStatus // "UNKNOWN"')
                                echo "📦 Tổng số component trong BOM: ${TOTAL_COMPS} | Trạng thái Policy: ${POLICY_STATUS}" | tee -a sca-reports/sca_crypto_inventory.txt

                                jq -r --arg proj "$PROJ" --arg re "$CRYPTO_REGEX" '
                                  (.items // [])[]
                                  | select((.componentName // "") | test($re; "i"))
                                  | [
                                      $proj,
                                      (.componentName // "N/A"),
                                      (.componentVersionName // "N/A"),
                                      ((.matchTypes // []) | join(";")),
                                      (.policyStatus // "N/A"),
                                      (((.securityRiskProfile.counts // []) | map(select(.countType == "CRITICAL") | .count) | first) // 0),
                                      (((.securityRiskProfile.counts // []) | map(select(.countType == "HIGH") | .count) | first) // 0)
                                    ]
                                  | @csv
                                ' "$BOM_FILE" >> sca-reports/sca_crypto_inventory.csv

                                jq -r --arg re "$CRYPTO_REGEX" '
                                  (.items // [])[]
                                  | select((.componentName // "") | test($re; "i"))
                                  | "   • " + (.componentName // "N/A") + " @ " + (.componentVersionName // "N/A")
                                    + " | Match: " + ((.matchTypes // []) | join(","))
                                    + " | Policy: " + (.policyStatus // "N/A")
                                    + " | CVE Crit/High: "
                                    + ((((.securityRiskProfile.counts // []) | map(select(.countType == "CRITICAL") | .count) | first) // 0) | tostring)
                                    + "/"
                                    + ((((.securityRiskProfile.counts // []) | map(select(.countType == "HIGH") | .count) | first) // 0) | tostring)
                                ' "$BOM_FILE" | tee -a sca-reports/sca_crypto_inventory.txt
                            done

                            CRYPTO_ROWS=$(($(wc -l < sca-reports/sca_crypto_inventory.csv) - 1))
                            echo "✅ Tổng số thư viện mật mã ghi nhận trong sca_crypto_inventory.csv: ${CRYPTO_ROWS}"
                        '''
                    }
                }
            }
        }

        stage('4. SAST (Coverity)') {
            when {
                anyOf {
                    triggeredBy 'TimerTrigger'
                    expression { return params.FORCE_COVERITY == true }
                }
            }
            steps {
                withCredentials([file(credentialsId: 'coverity-credentials', variable: 'COV_AUTH_KEY')]) {
                    script {
                        echo '--- [Step] Coverity SAST: Weak / Misuse Cryptography Test ---'
                        sh "rm -rf idir coverity-report coverity_results.json crypto_defects.txt crypto-usage-reports"

                        sh "${COV_BIN}/coverity capture --project-dir . --dir idir"

                        echo '--- [Info] Available Crypto Checkers (Coverity & Sigma) ---'
                        sh "${COV_BIN}/cov-analyze --dir idir --list-checkers | grep -iE 'CRYPTO|HASH|CIPHER|TLS|SSL|RANDOM|KEY|RSA|JWT' || true"

                        sh """
                            ${COV_BIN}/cov-analyze --dir idir \\
                                --all --webapp-security \\
                                -en RISKY_CRYPTO \\
                                -en WEAK_PASSWORD_HASH \\
                                --checker-option RISKY_CRYPTO:assume_fips_mode:false \\
                                --checker-option RISKY_CRYPTO:usage_report:true \\
                                --strip-path \$(pwd)
                        """

                        sh '''
                            mkdir -p crypto-usage-reports
                            if find idir -iname "*crypto*.csv" | grep -q .; then
                                find idir -iname "*crypto*.csv" -exec cp -t crypto-usage-reports/ {} +
                                echo "✅ Đã tạo Crypto Usage Report (CSV):"
                                ls -lh crypto-usage-reports/
                            else
                                echo "⚠️ Không tìm thấy file *crypto*.csv trong idir/"
                            fi
                        '''

                        sh """
                            ${COV_BIN}/cov-commit-defects --dir idir \\
                                --url ${COV_URL} \\
                                --stream ${COV_STREAM} \\
                                --auth-key-file "\$COV_AUTH_KEY" \\
                                --version "${COMMON_VERSION}" \\
                                --description "WebGoat Weak/Misuse Crypto Test - Build ${env.BUILD_NUMBER}"
                        """

                        sh "${COV_BIN}/cov-format-errors --dir idir --html-output coverity-report || true"
                        sh "${COV_BIN}/cov-format-errors --dir idir --json-output-v7 coverity_results.json || true"

                        if (fileExists('coverity_results.json')) {
                            def defectCount = sh(script: "jq '.issues | length' coverity_results.json", returnStdout: true).trim().toInteger()
                            echo "📊 Tổng số defect Coverity phát hiện: ${defectCount}"

                            sh '''
                                jq -r '
                                  (.issues // [])[]
                                  | select((.checkerName // "") != "HIBERNATE_BAD_HASHCODE")
                                  | select(
                                      ((.checkerName // "") | test("CRYPTO|HASH|CIPHER|TLS|SSL|RANDOM|JWT|PADDING|KEY|ASYMMETRIC"; "i"))
                                      or (((.checkerProperties.cweCategory // "") | tostring) | test("^(310|326|327|328|329|330|338|347|757|916)$"))
                                    )
                                  | "[" + (.checkerName // "N/A") + "] "
                                    + "[CWE-" + ((.checkerProperties.cweCategory // "N/A") | tostring) + "] "
                                    + "[" + (.checkerProperties.impact // "N/A") + "] "
                                    + (.strippedMainEventFilePathname // "N/A") + ":" + ((.mainEventLineNumber // 0) | tostring)
                                    + " -> " + (((.events // []) | map(select(.main == true) | .eventDescription) | first) // "N/A")
                                ' coverity_results.json | tee crypto_defects.txt
                            '''

                            def cryptoCount = sh(script: "wc -l < crypto_defects.txt", returnStdout: true).trim()
                            echo "🔐 Số lỗi liên quan đến Weak / Misuse Cryptography: ${cryptoCount}"
                        }
                    }
                }
            }
        }

        stage('5. Coverity Quality Gate (OWASP Check)') {
            when {
                anyOf {
                    triggeredBy 'TimerTrigger'
                    expression { return params.FORCE_COVERITY == true }
                }
            }
            steps {
                withCredentials([file(credentialsId: 'coverity-credentials', variable: 'COV_AUTH_KEY')]) {
                    script {
                        echo "🔍 Đang đối soát kết quả với Coverity View #${COV_VIEW_ID} (OWASP Web Top Ten)..."
                        sleep 10

                        def covUser = sh(script: "jq -r '.username // empty' \"\$COV_AUTH_KEY\" 2>/dev/null || echo ''", returnStdout: true).trim()
                        def covPass = sh(script: "jq -r '.key // empty' \"\$COV_AUTH_KEY\" 2>/dev/null || echo ''", returnStdout: true).trim()

                        def apiUrl = "${COV_URL}/api/v2/views/viewContents/${COV_VIEW_ID}?projectId=${COV_PROJECT_NAME}&rowCount=50"

                        def response = sh(
                            script: """
                                curl -s -k -u "${covUser}:${covPass}" \\
                                     -H "Accept: application/json" \\
                                     "${apiUrl}"
                            """,
                            returnStdout: true
                        ).trim()

                        def jsonResult = new groovy.json.JsonSlurper().parseText(response)
                        int totalDefects = (jsonResult.totalRows ?: 0) as Integer
                        def issues = jsonResult.viewRows ?: []

                        echo "📊 Kết quả từ View: Phát hiện ${totalDefects} lỗ hổng thỏa mãn bộ lọc."

                        if (totalDefects > 0) {
                            echo "⚠️ ===================== [QUALITY GATE WARNING - TEST MODE] ====================="
                            echo "Danh sách lỗi OWASP Top 10 (Medium & High) cần khắc phục:"
                            issues.take(15).each { item ->
                                def cid = item.cid ?: 'N/A'
                                def displayType = item.displayType ?: item.checkerName ?: 'Vulnerability'
                                def impact = item.displayImpact ?: item.severity ?: 'UNKNOWN'
                                def filePath = item.strippedMainEventFilePathname ?: item.mainEventFilePathname ?: 'N/A'
                                echo "   • [CID: ${cid}] [${impact}] ${displayType} - File: ${filePath}"
                            }
                            if (totalDefects > 15) {
                                echo "   ... và còn ${totalDefects - 15} lỗi khác."
                            }
                            echo "================================================================================"

                            unstable("⚠️ Quality Gate phát hiện ${totalDefects} lỗi OWASP Top 10 (Medium/High) - Tiếp tục hoàn tất build để xem báo cáo.")
                        } else {
                            echo "✅ [QUALITY GATE PASSED] Không có lỗi OWASP nào thuộc mức Medium/High."
                        }
                    }
                }
            }
        }
    }

    post {
        always {
            archiveArtifacts artifacts: '*.log, crypto_defects.txt, coverity_results.json, crypto-usage-reports/*.csv, coverity-report/**, sca-reports/**', allowEmptyArchive: true
        }
    }
}