
pipeline {
    agent any

    stages {
        stage('Hello World') {
            steps {
                echo 'Hello World'
            }
        }

        stage('Run Script') {
            steps {
                sh '''
                    chmod +x hello.sh
                    ./hello.sh
                '''
            }
        }
    }

    post {
        always {
            echo 'Pipeline finished (success, failure, or aborted).'
        }

        success {
            echo 'Pipeline executed successfully!'
        }

        failure {
    echo 'Pipeline failed!'

    mail(
        to: 'your-email@gmail.com',
        subject: "🚨 Build Failed | ${env.JOB_NAME} #${env.BUILD_NUMBER}",
        mimeType: 'text/html',
        body: """
        <html>
        <body style="font-family:Arial,sans-serif;
                     background-color:#f4f4f4;
                     padding:30px;">

            <div style="max-width:600px;
                        margin:auto;
                        background-color:white;
                        border-radius:10px;
                        overflow:hidden;">

                <div style="background-color:#b91c1c;
                            color:white;
                            padding:25px;
                            text-align:center;">
                    <h1>🚨 BUILD FAILED</h1>
                    <p>Jenkins CI/CD Notification</p>
                </div>

                <div style="padding:25px;">

                    <h2>Hello Developer,</h2>

                    <p>Your Jenkins pipeline has failed.
                    Please review the build details below.</p>

                    <table style="width:100%;
                                  border-collapse:collapse;">

                        <tr style="background-color:#f4f4f4;">
                            <td style="padding:12px;">
                                <b>Project Name</b>
                            </td>
                            <td>${env.JOB_NAME}</td>
                        </tr>

                        <tr>
                            <td style="padding:12px;">
                                <b>Build Number</b>
                            </td>
                            <td>#${env.BUILD_NUMBER}</td>
                        </tr>

                        <tr style="background-color:#f4f4f4;">
                            <td style="padding:12px;">
                                <b>Build Status</b>
                            </td>
                            <td style="color:#b91c1c;">
                                <b>FAILED</b>
                            </td>
                        </tr>

                        <tr>
                            <td style="padding:12px;">
                                <b>Environment</b>
                            </td>
                            <td>Jenkins CI/CD</td>
                        </tr>

                    </table>

                    <div style="text-align:center;
                                margin:30px 0;">

                        <a href="${env.BUILD_URL}console"
                           style="background-color:#b91c1c;
                                  color:white;
                                  padding:15px 30px;
                                  text-decoration:none;
                                  border-radius:6px;">
                            View Console Output
                        </a>

                    </div>

                    <p style="color:#666666;">
                        Please check the console logs
                        and resolve the issue.
                    </p>

                </div>

                <div style="background-color:#1f2937;
                            color:white;
                            padding:20px;
                            text-align:center;
                            font-size:12px;">
                    Automated notification from Jenkins CI/CD
                    <br>
                    DevOps Team | Do not reply
                </div>

            </div>
        </body>
        </html>
        """
    )
}

        aborted {
            echo 'Pipeline was aborted!'
        }
    }
}
