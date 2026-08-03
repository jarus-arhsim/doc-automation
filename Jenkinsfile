pipeline {

    agent {
        kubernetes {
            yamlFile 'build-pod-docs.yaml'
        }
    }

    stages {

        stage('Checkout And Get All Repos') {
            steps {
                git(
                    url: 'https://github.com/jarus-arhsim/config-repo.git',
                    branch: 'main',
                    credentialsId: '44e68fac-984a-47fe-83b0-dcd07ac13367' // github key
                )
            }
        }

        stage('Install Tools') {
            steps {
                sh '''
                    apt-get update -qq > /dev/null 2>&1
                    apt-get install -y -qq curl pandoc jq > /dev/null 2>&1
                    echo "Tools installed: curl $(curl --version | head -n1), pandoc $(pandoc --version | head -n1 | awk '{print $2}'), jq $(jq --version)"
                '''
            }
        }

        stage('Create Readme Confluence') {
            steps {
                script {
                    def inc = 1
                    def content = readFile('all.groovy')
                    def repos = []
                    boolean insidePipelines = false

                    content.split('\n').each { line ->
                        line = line.trim()
                        if (line.startsWith("def pipelines = [")) {
                            insidePipelines = true
                            return
                        }
                        if (insidePipelines && line.startsWith("pipelines.each")) {
                            insidePipelines = false
                            return
                        }
                        if (insidePipelines && line.contains("repo: '")) {
                            int start = line.indexOf("repo: '") + "repo: '".length()
                            int end = line.indexOf("'", start)

                            if (start > "repo: '".length() - 1 && end > start) {
                                repos.add(line.substring(start, end))
                            }
                        }
                    }

                    repos = repos.unique()

                    if (repos.isEmpty()) {
                        error("No repositories found in jobs/all.groovy")
                    }

                    echo "=========================================="
                    echo "Found ${repos.size()} repositories to scan"
                    echo "=========================================="

                    repos.each {
                        echo it
                    }

                    repos.each { repo ->
                        echo "#################################################"
                        echo "######### Initializing Process #########"
                        echo "#################################################"

                        def repoName = repo.tokenize('/').last().replace('.git', '')
                        echo "Scanning ${repoName}"

                        dir(repoName) {
                            deleteDir()
                            try {
                                try {
                                    echo "Trying branch 'main'..."
                                    git(
                                        url: repo,
                                        branch: 'main',
                                        credentialsId: 'jenkins-devops-ci-ssh-key'
                                    )
                                } catch (Exception ex) {
                                    echo "'main' not found. Trying 'master'..."
                                    deleteDir()
                                    git(
                                        url: repo,
                                        branch: 'master',
                                        credentialsId: 'jenkins-devops-ci-ssh-key'
                                    )
                                }

                                def markdownFiles = sh(
                                    script: 'find . -type f -name "*.md"',
                                    returnStdout: true
                                ).trim()

                                if (!markdownFiles) {
                                    echo "No markdown files found in ${repoName}"
                                    return
                                }

                                markdownFiles.split('\n').each { pom ->
                                    echo "File Name : ${pom}"
//                                     def pomDir = pom.contains("/")
//                                             ? pom.substring(0, pom.lastIndexOf('/'))
//                                             : "."
                                    def pomDir = pom.replace('/', ' ').replace('.', ' ')
                                    echo "-------------------------------------------"
                                    echo "Scanning .md file"
                                    echo "Repository : ${repoName}"
                                    echo "Module     : ${pomDir}"
                                    echo "-------------------------------------------"

                                    def pageTitle = "${repoName}-${pomDir}-${inc}".toUpperCase()
                                    inc = inc + 1     
                                    echo "Confluence Page Title set to: ${pageTitle}"
                                    env.PAGE_TITLE = pageTitle
                                    env.CONFLUENCE_URL = 'https://surajmishra574619.atlassian.net/wiki'
                                    env.SPACE_KEY = '~7120208ceee519574f4a69972f053cbc843709'
                                    env.PARENT_PAGE_ID = '360449'
                                    echo "Converting Markdown to HTML..."
                                    sh "pandoc '${pom}' -f markdown -t html -o README.html"      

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

                                            echo "URL : $CONFLUENCE_URL"

                                            echo "Space: $SPACE_KEY"
                                            echo "Title: $PAGE_TITLE"
                                            echo "EMAIL: $CONF_EMAIL"
                                            echo "Token:$CONF_TOKEN"
                                            echo "Full User: $CONF_EMAIL:$CONF_TOKEN"

                                            echo "========================================="

                                            curl -sf \
                                              --user "$CONF_EMAIL:$CONF_TOKEN" \
                                              -G \
                                              --data-urlencode "cql=space=\\"$SPACE_KEY\\" AND title=\\"$PAGE_TITLE\\"" \
                                              -o search.json \
                                              "$CONFLUENCE_URL/rest/api/content/search"

                                            echo "--- Search Response Content ---"
                                            cat search.json
                                            echo "------------------------------"

                                            PAGE_ID=$(jq -r '.results[0].id // empty' search.json)
                                            HTML_JSON=$(jq -Rs . README.html)

                                            echo "Found existing PAGE_ID: '$PAGE_ID'"

                                            if [ -z "$PAGE_ID" ]; then

                                                echo "========================================="
                                                echo "Page does not exist. Creating new page..."
                                                echo "========================================="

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

                                                    echo "Payload created for new page. Sending POST request..."

                                                curl -sf \
                                                    --user "$CONF_EMAIL:$CONF_TOKEN" \
                                                    -H "Content-Type: application/json" \
                                                    -X POST \
                                                    --data @payload.json \
                                                    -o create.json \
                                                    "$CONFLUENCE_URL/rest/api/content"

                                                    echo "--- Create Response Content ---"
                                                    cat create.json
                                                    echo "-------------------------------"

                                                PAGE_ID=$(jq -r '.id' create.json)

                                                echo "PAGE_EXISTS=false" > page.properties
                                                echo "PAGE_ID=$PAGE_ID" >> page.properties
                                                echo "New page created successfully with ID: $PAGE_ID"

                                            else
                                                echo "========================================="
                                                echo "Page exists (ID: $PAGE_ID). Fetching version..."
                                                echo "========================================="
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

                                                echo "Payload created for update. Sending PUT request..."
                                                HTTP_CODE=$(curl -s \
                                                    --user "$CONF_EMAIL:$CONF_TOKEN" \
                                                    -H "Content-Type: application/json" \
                                                    -X PUT \
                                                    --data @payload.json \
                                                    -o response.json \
                                                    -w "%{http_code}" \
                                                    "$CONFLUENCE_URL/rest/api/content/$PAGE_ID")
                                                echo "Confluence API HTTP Response Code: $HTTP_CODE"
                                                if [ "$HTTP_CODE" != "200" ]; then
                                                    echo "Error updating page! Server response:"
                                                    cat response.json
                                                    exit 1
                                                fi

                                                echo "Page updated successfully."
                                            fi
                                        '''
                                    }
                                } // Closed markdownFiles.split.each
                            } catch (Exception e) {
                                echo "md file scan failed for ${repoName}"
                                echo e.getMessage()
                                return
                            }
                        }
                    }
                }
            }
        }
    }
}
