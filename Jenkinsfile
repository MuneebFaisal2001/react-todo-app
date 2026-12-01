pipeline {
    agent any

    stages {
        stage('Checkout Code') {
            steps {
                git branch: 'main', url: 'https://github.com/MuneebFaisal2001/react-todo-app.git'
            }
        }

        stage('Deploy to Ubuntu VM') {
            steps {
                sshPublisher(
                    publishers: [
                        sshPublisherDesc(
                            configName: 'Ubuntu-VM', // Note: Apne Jenkins SSH Server ka exact naam likhein
                            transfers: [
                                sshTransfer(
                                    cleanRemote: false,
                                    excludes: '.git/**, node_modules/**',
                                    execCommand: '''
                                        cd ~/deployments
                                        npm install
                                        npm run build
                                        pm2 restart my-app || pm2 start server.js --name "my-app"
                                        pm2 save
                                    ''',
                                    execTimeout: 120000,
                                    flatten: false,
                                    makeEmptyDirs: false,
                                    noDefaultExcludes: false,
                                    patternSeparator: '[, ]+',
                                    remoteDirectory: '',
                                    remoteDirectorySDF: false,
                                    removePrefix: '',
                                    sourceFiles: '**/*'
                                )
                            ],
                            usePromotionTimestamp: false,
                            useWorkspaceInPromotion: false,
                            verbose: true
                        )
                    ]
                )
            }
        }
    }
}