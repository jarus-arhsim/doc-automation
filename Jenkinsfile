pipeline {

    agent {
        kubernetes {
            yamlFile 'build-pod-docs.yaml'
        }
    }

    stages {

        stage('Checkout Source') {
            steps {
                checkout scm
                sh 'pwd && ls -la'
            }
        }

        stage('Create Readme Confluence') {
            steps {
                script {
                    def readmeChanged = false
                    for (changeSet in currentBuild.changeSets) {
                        for (entry in changeSet.items) {
                            for (file in entry.affectedFiles) {
                                if (file.path.endsWith('README.md')) {
                                    readmeChanged = true
                                    break
                                }
                            }
                        }
                        if (readmeChanged) {
                            break
                        }
                    }

                    // This command reliably finds the branch name even in a detached HEAD state
                    def branchName = sh(script: 'git branch -r --contains HEAD | sed -n "s/.*\\/\\(.*\\)/\\1/p" | head -n 1', returnStdout: true).trim()
                    echo "Current branch is: '${branchName}'"

                    if ((branchName == 'main' || branchName == 'master') && readmeChanged) {
                        echo "README.md changed on main branch. Proceeding with documentation update."

                        def pom = readMavenPom()
                        def artifactId = pom.artifactId
                        def pageTitle = "${artifactId}-doc"
                        echo "Confluence Page Title set to: ${pageTitle}"

                        env.PAGE_TITLE = pageTitle
                        env.CONFLUENCE_URL = 'https://plaza-trial-docs.atlassian.net/wiki'
                        env.SPACE_KEY = 'DEV'
                        env.PARENT_PAGE_ID = '9601025'
                        env.README_FILE = 'README.md'

                        stage('Install Tools') {
                            sh '''
                                apt-get update -qq > /dev/null 2>&1
                                apt-get install -y -qq curl pandoc jq > /dev/null 2>&1
                                echo "Tools installed: curl $(curl --version | head -n1), pandoc $(pandoc --version | head -n1 | awk '{print $2}'), jq $(jq --version)"
                            '''
                        }

                        stage('Validate README') {
                            if (!fileExists(env.README_FILE)) {
                                error "README.md not found."
                            }
                            echo "README.md found."
                        }

                        stage('Convert Markdown') {
                            echo "Converting Markdown to HTML..."
                            sh "pandoc '${env.README_FILE}' -f markdown -t html -o README.html"
                        }

                        stage('Publish Documentation') {

                            withCredentials([
                                    usernamePassword(
                                            credentialsId: 'confluence-creds',
                                            usernameVariable: 'CONF_EMAIL',
                                            passwordVariable: 'CONF_TOKEN'
                                    )
                            ]) {

                                sh '''
                                set -e

                                echo "========================================="
                                echo "Searching Confluence Page"
                                echo "========================================="

                                curl -sf \
                                  --user "$CONF_EMAIL:$CONF_TOKEN" \
                                  -G \
                                  --data-urlencode "cql=space=\\"$SPACE_KEY\\" AND title=\\"$PAGE_TITLE\\"" \
                                  -o search.json \
                                  "$CONFLUENCE_URL/rest/api/content/search"

                                PAGE_ID=$(jq -r '.results[0].id // empty' search.json)
                                HTML_JSON=$(jq -Rs . README.html)

                                if [ -z "$PAGE_ID" ]; then

                                    echo "Creating new page..."

                                    jq -n \
                                        --arg title "$PAGE_TITLE" \
                                        --arg space "$SPACE_KEY" \
                                        --arg ancestor "$PARENT_PAGE_ID" \
                                        --argjson html "$HTML_JSON" \
                                        '{
                                            type:"page",
                                            title:$title,
                                            space:{key:$space},
                                            ancestors:[{id:$ancestor}],
                                            body:{storage:{value:$html,representation:"storage"}}
                                        }' > payload.json

                                    curl -sf \
                                        --user "$CONF_EMAIL:$CONF_TOKEN" \
                                        -H "Content-Type: application/json" \
                                        -X POST \
                                        --data @payload.json \
                                        -o create.json \
                                        "$CONFLUENCE_URL/rest/api/content"

                                    PAGE_ID=$(jq -r '.id' create.json)

                                    echo "PAGE_EXISTS=false" > page.properties
                                    echo "PAGE_ID=$PAGE_ID" >> page.properties

                                else

                                    curl -sf \
                                        --user "$CONF_EMAIL:$CONF_TOKEN" \
                                        -o version.json \
                                        "$CONFLUENCE_URL/rest/api/content/$PAGE_ID?expand=version"

                                    VERSION=$(jq '.version.number' version.json)
                                    NEXT_VERSION=$((VERSION+1))

                                    jq -n \
                                        --arg id "$PAGE_ID" \
                                        --arg title "$PAGE_TITLE" \
                                        --argjson version "$NEXT_VERSION" \
                                        --argjson html "$HTML_JSON" \
                                        '{
                                            id:$id,
                                            type:"page",
                                            title:$title,
                                            version:{number:$version},
                                            body:{storage:{value:$html,representation:"storage"}}
                                        }' > payload.json

                                    HTTP_CODE=$(curl -s \
                                        --user "$CONF_EMAIL:$CONF_TOKEN" \
                                        -H "Content-Type: application/json" \
                                        -X PUT \
                                        --data @payload.json \
                                        -o response.json \
                                        -w "%{http_code}" \
                                        "$CONFLUENCE_URL/rest/api/content/$PAGE_ID")

                                    if [ "$HTTP_CODE" != "200" ]; then
                                        cat response.json
                                        exit 1
                                    fi

                                    echo "Page updated successfully."
                                fi
                                '''
                            }
                        }
                    } else {
                        echo "Skipping documentation update. Condition check failed. Branch: '${branchName}', Readme Changed: ${readmeChanged}"
                    }
                }
            }
        }
    }
}