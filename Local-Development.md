## Running The Agony Engine Locally

You just need to have [Docker](https://www.docker.com/get-docker) installed to run The Agony Engine locally.

1. Grab a copy of `docker-compose.yml` from the root of the project and put it in an empty directory on your computer.
1. Open a terminal and run: `docker-compose up`

At this point Docker will download PostgreSQL, ActiveMQ and The Agony Engine's containers from Docker Hub, configure them and start them up for you. When you see a message like `Started AgonyEngine in 10.786 seconds (JVM running for 11.719)` in the log, point your browser at http://localhost:8080 and you should see the MUD's website.

## Hacking on The Agony Engine

If you're interested in changing the code for The Agony Engine, it's pretty easy to get a development environment started. You'll need JDK 8 installed, and I'd strongly recommend a programmer's editor like IntelliJ IDEA.

1. Clone the code from GitHub and make some changes.
1. To build, type `./gradlew clean build` in the project root.
1. Wait for Gradle to build, run tests, build the Docker container and compute the test coverage.
1. Run `docker-compose up` to start the MUD locally. You can connect a remote debugger to port 5005 of the container if you need to.

If you'd like to compile without running tests, you can run `./gradlew clean build -x check`. Doing so can greatly speed up your development cycle, but don't forget to run the tests from time to time!