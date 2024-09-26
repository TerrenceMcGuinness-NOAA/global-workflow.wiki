To configure Jenkins to increase the timeout for checking out submodules during the SCM checkout step, you can adjust the SCM checkout options in your Jenkins pipeline configuration. Here’s how you can do it:

### Step-by-Step Guide

1. **Update Jenkins Pipeline Configuration**:
   - Modify your Jenkinsfile to include a timeout for the SCM checkout step.

2. **Set Timeout for Submodule Checkout**:
   - Use the [`checkout`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fhome%2Ftmcguinness%2FNOAA-EMC%2FGlobal%2Fglobal-workflow_forked%2F.github%2Fworkflows%2Fpw-ci-hera-ssh.yaml%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A18%2C%22character%22%3A2%7D%7D%5D%2C%2229d010da-4b06-4d82-ad9d-ff9d8a84e442%22%5D "Go to definition") step with a custom timeout.

### Example Jenkinsfile Update

Here’s an example of how you can update your Jenkinsfile to increase the timeout for checking out submodules:

```groovy
pipeline {
    agent any

    stages {
        stage('Checkout') {
            steps {
                script {
                    // Set a custom timeout for the SCM checkout step
                    timeout(time: 30, unit: 'MINUTES') {
                        checkout([
                            $class: 'GitSCM',
                            branches: [[name: '*/main']],
                            doGenerateSubmoduleConfigurations: false,
                            extensions: [
                                [$class: 'SubmoduleOption', disableSubmodules: false, parentCredentials: true, recursiveSubmodules: true, reference: '', trackingSubmodules: false],
                                [$class: 'CheckoutOption', timeout: 30] // Set the timeout for the checkout step
                            ],
                            submoduleCfg: [],
                            userRemoteConfigs: [[url: 'https://github.com/your-org/your-repo.git']]
                        ])
                    }
                }
            }
        }

        stage('Build') {
            steps {
                echo 'Building...'
                // Add your build steps here
            }
        }

        stage('Test') {
            steps {
                echo 'Testing...'
                // Add your test steps here
            }
        }

        stage('Deploy') {
            steps {
                echo 'Deploying...'
                // Add your deploy steps here
            }
        }
    }
}
```

### Explanation

1. **Timeout Block**:
   - The [`timeout`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fhome%2Ftmcguinness%2FNOAA-EMC%2FGlobal%2Fglobal-workflow_forked%2F.github%2Fworkflows%2Fpw-ci-hera-ssh.yaml%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A20%2C%22character%22%3A4%7D%7D%5D%2C%2229d010da-4b06-4d82-ad9d-ff9d8a84e442%22%5D "Go to definition") block is used to set a custom timeout for the SCM checkout step. In this example, the timeout is set to 30 minutes.

2. **Checkout Step**:
   - The [`checkout`](command:_github.copilot.openSymbolFromReferences?%5B%22%22%2C%5B%7B%22uri%22%3A%7B%22scheme%22%3A%22file%22%2C%22authority%22%3A%22%22%2C%22path%22%3A%22%2Fhome%2Ftmcguinness%2FNOAA-EMC%2FGlobal%2Fglobal-workflow_forked%2F.github%2Fworkflows%2Fpw-ci-hera-ssh.yaml%22%2C%22query%22%3A%22%22%2C%22fragment%22%3A%22%22%7D%2C%22pos%22%3A%7B%22line%22%3A18%2C%22character%22%3A2%7D%7D%5D%2C%2229d010da-4b06-4d82-ad9d-ff9d8a84e442%22%5D "Go to definition") step is configured to use the `GitSCM` class with submodule options. The `SubmoduleOption` extension is used to enable recursive submodule checkout.
   - The `CheckoutOption` extension is used to set the timeout for the checkout step.

### Summary

By updating your Jenkinsfile to include a custom timeout for the SCM checkout step, you can increase the time allowed for checking out submodules. This helps prevent timeout errors during the checkout process, especially for repositories with large submodules or slow network connections. Adjust the timeout value as needed based on your specific requirements.