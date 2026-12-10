# VProfile Application

VProfile is a Java Spring MVC web application packaged as a WAR and deployed to
Apache Tomcat. It includes account management and integrations for MySQL,
RabbitMQ, Memcached, and Elasticsearch.

## Technology stack

- Java 21 runtime (the Maven compiler source and target are currently Java 17)
- Maven and WAR packaging
- Apache Tomcat 10
- Docker

## Prerequisites

For local development, install Java 21 and Maven. To build or run the container
image, install Docker.

The application expects its backing services to be reachable. Their current
connection settings are in
[`src/main/resources/application.properties`](src/main/resources/application.properties):

- MySQL on port `3306`, database `accounts`
- Memcached on port `11211`
- RabbitMQ on port `5672`
- Elasticsearch on port `9300`

Update these settings for your environment. Keep credentials and other secrets
out of source control.

## Build and test

From the repository root, run:

```bash
mvn clean verify
```

Maven writes the WAR file to `target/vprofile-v2.war`.

## Build and run the Docker image

The multi-stage Dockerfile builds the WAR and copies it into Tomcat:

```bash
docker build \
  --file Docker-files/app/multistage/Dockerfile \
  --tag vprofile-app:local \
  .
```

Run it with port 8080 exposed:

```bash
docker run --rm --publish 8080:8080 vprofile-app:local
```

The app is available at [http://localhost:8080](http://localhost:8080) when
its required backing services are also configured and reachable from the
container.

## CI/CD

The workflow is defined in [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

- Pushes to feature branches do not trigger this workflow.
- Pull requests targeting `main` build and test the Maven project, generate a
  Checkstyle report, run a SonarQube scan, and check the SonarQube quality gate.
- Pushes to `main` build the Docker image, push it to Amazon ECR Public with a
  seven-character commit SHA tag and a `latest` tag, and update `app.image` and
  `app.tag` in `helm/vprofile/values.yaml` in the Helm repository. The image is
  publicly pullable.

Configure these GitHub Actions secrets:

- `SONAR_TOKEN`
- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `HELM_REPO_USER`
- `GITOPS_PAT` — needs permission to push changes to the Helm repository

Configure these GitHub Actions variables:

- `ECR_PUBLIC_REPOSITORY` — public repository name; defaults to `ecrdemo-profile`
- `HELM_REPO_NAME` — the Helm repository name
- `SONAR_HOST_URL` — the URL of the self-hosted SonarQube server

The workflow creates the public repository (default name `ecrdemo-profile`) in
Amazon ECR Public in `us-east-1` if it does not exist. The AWS identity used by
GitHub Actions needs these IAM permissions:

- Describe: `ecr-public:DescribeRegistries`, `ecr-public:DescribeRepositories`
- Create: `ecr-public:CreateRepository`
- Authenticate: `ecr-public:GetAuthorizationToken`, `sts:GetServiceBearerToken`
- Push: `ecr-public:BatchCheckLayerAvailability`,
  `ecr-public:InitiateLayerUpload`, `ecr-public:UploadLayerPart`,
  `ecr-public:CompleteLayerUpload`, `ecr-public:PutImage`

AWS organization policies can still restrict these actions.

To block merging when the SonarQube quality gate fails, configure the
repository's `main` branch protection rules to require the
**Build, Test, Checkstyle & SonarQube** status check.
