### Setting Up Gita with Docker

### Step 1: Set Up Gitea with Docker

1. **Create a Docker Compose File**:
   Create a `docker-compose.yml` file to define the Gitea service.

```yaml
version: '3'

services:
  gitea:
    image: gitea/gitea:latest
    container_name: gitea
    environment:
      - USER_UID=1000
      - USER_GID=1000
    volumes:
      - ./gitea:/data
    ports:
      - "3000:3000"
      - "222:22"
    restart: always
```

2. **Create Directories for Gitea Data**:
   Create a directory to store Gitea data on your host machine.

```sh
mkdir -p ~/gitea
```

3. **Start the Gitea Service**:
   Navigate to the directory containing the `docker-compose.yml` file and run the following command to start the Gitea service:

```sh
docker-compose up -d
```

4. **Access Gitea**:
   Open your web browser and go to `http://localhost:3000`. You should see the Gitea setup page.

5. **Configure Gitea**:
   Follow the on-screen instructions to configure your Gitea instance. You'll need to set up the database, administrator account, and other settings.

### Step 2: Set Up Jenkins with Docker

1. **Create a Docker Compose File**:
   Create a `docker-compose.yml` file to define the Jenkins service.

```yaml
version: '3'

services:
  jenkins:
    image: jenkins/jenkins:lts
    container_name: jenkins
    ports:
      - "8080:8080"
      - "50000:50000"
    volumes:
      - ./jenkins_home:/var/jenkins_home
    restart: always
```

2. **Create Directories for Jenkins Data**:
   Create a directory to store Jenkins data on your host machine.

```sh
mkdir -p ~/jenkins_home
```

3. **Start the Jenkins Service**:
   Navigate to the directory containing the `docker-compose.yml` file and run the following command to start the Jenkins service:

```sh
docker-compose up -d
```

4. **Access Jenkins**:
   Open your web browser and go to `http://localhost:8080`. You should see the Jenkins setup page.

5. **Configure Jenkins**:
   Follow the on-screen instructions to configure your Jenkins instance. You'll need to set up the administrator account and install necessary plugins.

### Step 3: Configure Webhooks in Gitea

1. **Create a Repository in Gitea**:
   Create a new repository in Gitea.

2. **Configure Webhooks**:
   - Go to the repository settings.
   - Navigate to "Webhooks".
   - Add a new webhook with the following details:
     - **URL**: `http://localhost:8080/github-webhook/`
     - **Content type**: `application/json`
     - **Secret**: (optional, but recommended for security)

### Step 4: Configure Jenkins to Receive Webhooks

1. **Install GitHub Integration Plugin**:
   - Go to Jenkins dashboard.
   - Navigate to "Manage Jenkins" -> "Manage Plugins".
   - Install the "GitHub Integration Plugin".

2. **Create a New Job**:
   - Create a new job in Jenkins.
   - In the job configuration, go to "Build Triggers".
   - Check "GitHub hook trigger for GITScm polling".

3. **Configure the Job**:
   - Set up the job to pull the repository from Gitea.
   - Add necessary build steps.

### Step 5: Test the Setup

1. **Push Changes to Gitea**:
   Push some changes to the repository in Gitea.

2. **Check Jenkins**:
   Jenkins should receive the webhook and trigger the job.

### Summary

By following these steps, you can set up a local GitHub-like server using Gitea and test webhooks against a Jenkins server. This setup allows you to simulate a GitHub environment and test CI/CD pipelines locally.