Yes, you can achieve similar functionality using the Community Edition of GitLab. Below is a step-by-step guide to translate the provided GitHub Actions workflow into a GitLab CI/CD pipeline.

### Step-by-Step Plan

1. **Create a GitLab Project**:
   - Create a new project in GitLab to mirror your GitHub repository.

2. **Set Up Repository Mirroring**:
   - Configure the GitLab project to mirror the GitHub repository.

3. **Create a `.gitlab-ci.yml` File**:
   - Define your CI/CD pipeline in a `.gitlab-ci.yml` file.

4. **Configure GitLab Runners**:
   - Set up and configure self-hosted GitLab runners to run your CI/CD jobs.

### Detailed Steps

#### 1. Create a GitLab Project

1. Log in to your GitLab instance.
2. Click on the `New Project` button.
3. Select `Import project` and then `Repo by URL`.
4. Enter the GitHub repository URL and provide a name for your GitLab project.
5. Click `Create project`.

#### 2. Set Up Repository Mirroring

1. Go to your GitLab project.
2. Navigate to `Settings` > `Repository`.
3. Scroll down to the `Mirroring repositories` section.
4. Click on `Mirror a repository`.
5. Enter the GitHub repository URL.
6. Set the mirror direction to `Pull` (GitLab will pull changes from GitHub).
7. Enter your GitHub credentials (username and personal access token).
8. Click `Mirror repository`.

#### 3. Create a `.gitlab-ci.yml` File

Create a `.gitlab-ci.yml` file in your GitHub repository to define your CI/CD pipeline. Here’s an example based on your provided GitHub Actions workflow:

```yaml
stages:
  - test

ci_pytest:
  stage: test
  image: ubuntu:latest
  before_script:
    - apt-get update
    - apt-get install -y python3 python3-pip perl libxml-libxml-perl libxml-libxslt-perl libdatetime-perl
    - python3 -m pip install --upgrade pip
    - pip3 install pytest wxflow wget
  script:
    - mkdir -p /scratch1/NCEPDEV
    - cd $CI_PROJECT_DIR/sorc
    - git submodule update --init
    - ./link_workflow.sh
  cache:
    key: ${CI_COMMIT_REF_SLUG}
    paths:
      - $HOME/rocoto
  after_script:
    - if [ ! -d "$HOME/rocoto/bin" ]; then
        git clone https://github.com/christopherwharrop/rocoto.git $HOME/rocoto;
        cd $HOME/rocoto;
        ./INSTALL;
      fi
    - echo "$HOME/rocoto/bin" >> $CI_PROJECT_DIR/.bashrc
```

### Explanation

- **Stages**: Defines the stages of the pipeline.
- **ci_pytest**: Defines the job to run unit tests.
  - **image**: Specifies the Docker image to use.
  - **before_script**: Installs dependencies.
  - **script**: Runs the test commands.
  - **cache**: Caches the Rocoto installation.
  - **after_script**: Installs Rocoto if not already installed.

#### 4. Configure GitLab Runners

1. **Install GitLab Runner**:
   - Follow the [official GitLab Runner installation guide](https://docs.gitlab.com/runner/install/) to install GitLab Runner on your self-hosted machine.

2. **Register GitLab Runner**:
   - Register the runner with your GitLab instance using the following command:
     ```sh
     sudo gitlab-runner register
     ```
   - Follow the prompts to enter your GitLab instance URL, registration token, and other details.

3. **Configure Runner**:
   - Ensure the runner is configured to use the Docker executor or shell executor, depending on your setup.

### Summary

By following these steps, you can mirror your GitHub repository in GitLab and use GitLab's self-hosted runners for continuous integration tests. This setup allows you to leverage GitLab's CI/CD capabilities while keeping your source code in GitHub.