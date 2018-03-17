## Running The Agony Engine Locally

You just need to have [Docker](https://www.docker.com/get-docker) installed to run The Agony Engine locally.

1. Grab a copy of `docker-compose.yml` from the root of the project and put it in an empty directory on your computer.
1. Open a terminal and run: `docker-compose up`

At this point Docker will download both PostgreSQL and The Agony Engine's containers from Docker Hub, configure them and start them up for you. When you see a message like `Started AgonyEngine in 10.786 seconds (JVM running for 11.719)` in the log, point your browser at http://localhost:8080 and you should see the MUD's website.

## Hacking on The Agony Engine

If you're interested in changing the code for The Agony Engine, it's pretty easy to get a development environment started.

1. Clone the code from GitHub and make some changes.
1. To build, type `./gradlew clean build` in the project root.
1. Wait for Gradle to build, run tests, build the Docker container and compute the test coverage.
1. Run `docker-compose up` to start the MUD locally. You can connect a remote debugger to port 5005 of the container if you need to.

## Contributing to The Agony Engine

If you'd like to contribute code, here's how to get started.

1. Look in the GitHub issues for anything similar to what you'd like to do. If there is nothing, feel free to open a new issue. It's best to discuss new features with the project maintainers and get the OK before spending a lot of time working on a contribution. We'd like to avoid duplicate efforts and things that aren't in line with our vision for the project.
1. Once you have an issue assigned to you, fork the project if necessary and get your local development environment set up as described above. Make your changes and test them.
1. Try to follow the existing code style as best as possible. Be sure to write unit tests that cover your new code.
1. When you're ready, submit a pull request. The project maintainers will take a look and possibly suggest some changes. When it's good to go, they'll merge it into master for you.