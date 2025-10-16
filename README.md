# Tlias Fullstack (Docker)

A simple Docker-based packaging of the Tlias Java web application with a bundled MySQL data directory and nginx proxy configuration. This repository contains a Dockerfile to build the application image, a `docker-compose.yml` to launch the app together with MySQL and nginx, and supporting files (JDK archive, `tlias.jar`, MySQL data and configs, nginx configs).

> Note: This README assumes the repository root is `docker-tlias-fullstack` and that `tlias.jar` and `jdk17.tar.gz` are present in the root (they are included in this workspace snapshot).

## Quick overview

- Application: Java Spring/standalone JAR (tlias.jar)
- Base image: CentOS 7 (Dockerfile provided)
- Java runtime: JDK 17 (archive `jdk17.tar.gz` copied into image)
- Database: MySQL (data in `mysql/data`, config in `mysql/conf`)
- HTTP proxy/static: nginx (config in `nginx/conf`, content under `nginx/html`)
- Orchestration: `docker-compose.yml` (launches app, mysql, nginx)

## Repository structure (important files)

- `Dockerfile` — builds a Docker image that extracts `jdk17.tar.gz`, sets JAVA_HOME, copies `tlias.jar`, and runs it.
- `docker-compose.yml` — brings up services (app, MySQL, nginx). Use this for local development / demo.
- `tlias.jar` — application JAR (must exist in repo root for the Docker build to succeed).
- `jdk17.tar.gz` — JDK archive used by the Dockerfile.
- `mysql/` — MySQL config and data (persistent host-mounted data included in the workspace snapshot).
  - `mysql/conf/`
  - `mysql/data/`
  - `init/tlias.sql` — initial SQL to seed database (if you want to reinitialize).
- `nginx/` — nginx configuration and static html files.

(There may be additional files in the workspace; the list above highlights the most relevant ones.)

## Prerequisites

- Docker (Engine) installed
- Docker Compose (if you plan to use `docker-compose.yml`)
- On Windows: run commands in an elevated `cmd.exe` or PowerShell if you need to manage services or ports

## Build & Run

Two common ways to run the project:

1) Using docker-compose (recommended)

This will build the images (if required) and start the application, MySQL and nginx as configured in `docker-compose.yml`.

Open a cmd.exe and run:

```cmd
cd \path\to\docker-tlias-fullstack
docker-compose up -d --build
```

Check logs:

```cmd
docker-compose logs -f
```

Stop and remove containers:

```cmd
docker-compose down
```

2) Build and run the app image manually

If you only want to build the application image (without compose):

```cmd
cd \path\to\docker-tlias-fullstack
docker build -t tlias:latest .
```

Then run it:

```cmd
docker run --rm -p 8080:8080 --name tlias-app tlias:latest
```

Notes:
- The `Dockerfile` expects `jdk17.tar.gz` and `tlias.jar` to be in the build context (repository root). If they are missing, the build will fail.
- If you use `docker-compose`, check volume paths in `docker-compose.yml` — on Windows, docker-compose may expect Windows absolute paths for host-mounted volumes. Consider using named volumes for cross-platform portability.

## Ports

- Application: 8080 (exposed from container in the Dockerfile; mapped by compose or `docker run`)
- nginx: typically 80 (if compose exposes it)
- MySQL: 3306 (if exposed by compose; usually it’s recommended to keep it internal)

## Environment and Configuration

- The Dockerfile sets JAVA_HOME to `/usr/local/jdk-17.0.10` and adds it to PATH.
- MySQL configuration and data lives under `mysql/` in the repository. If you start MySQL with a host-mounted data directory, it will persist between runs.
- If you need to change application properties (DB URL, credentials, etc.), update the appropriate configuration file or environment variables in `docker-compose.yml` or rebuild the image with updated configuration.

## Troubleshooting

- Build fails because `tlias.jar` or `jdk17.tar.gz` is missing: ensure those files exist in the repository root before running `docker build` or `docker-compose up --build`.
- Permission errors on Windows when mounting `mysql/data`: Ensure Docker Desktop has file sharing enabled for the drive containing the project, or use Docker named volumes instead of host paths.
- App doesn't start / crashes: inspect container logs to see Java stack traces:

```cmd
docker logs <container_id_or_name>
```

- Compose fails to bind ports: verify ports are free on the host (no other service using 8080/80). Use `netstat -ano | findstr :8080` on Windows to check.

## Development notes & suggestions

- For easier image base and security updates, you may want to use an OpenJDK base image (for example `eclipse-temurin:17-jdk` or `openjdk:17-jdk`) instead of bundling `jdk17.tar.gz`. This simplifies the Dockerfile and reduces build context size.
- Use Docker named volumes for `mysql` data for portability across platforms.
- Consider multi-stage builds if you ever build the JAR inside this repo; currently the repo expects a pre-built `tlias.jar`.

## Contributing

Contributions are welcome. Typical workflow:

- Fork this repository
- Create a feature branch
- Make changes and add tests if appropriate
- Open a pull request describing your change

If you want help with improving the Dockerfile (e.g., switching to official OpenJDK images or adding healthchecks), open an issue describing your goals.

## License

This repository does not include an explicit license file. If you wish to publish or share the code under an open-source license, add a `LICENSE` file (MIT or Apache-2.0 are common choices).

## Contact

If you need help, provide details about:
- Commands you ran
- Exact error output (logs)
- Which OS and Docker versions you are using

Happy Dockerizing!
