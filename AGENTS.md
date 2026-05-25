# AI Agent Instructions

## Project overview
- Java Spring Boot application using Gradle.
- Target Java version: 17 via Gradle toolchain.
- Single module project with main application in `src/main/java/com/example/demo/DemoApplication.java`.
- Tests live in `src/test/java/com/example/demo/`.

## Build and run
- Build and test with Gradle wrapper:
  - `./gradlew clean build`
  - `./gradlew test`
  - `./gradlew bootRun`
- On Windows, use `gradlew.bat` if the shell does not support `./gradlew`.

## Key files
- `build.gradle` - project plugins, dependencies, toolchain, test configuration.
- `settings.gradle` - Gradle settings for the root project.
- `src/main/resources/application.yaml` - Spring Boot configuration.
- `HELP.md` - additional Gradle and Spring Boot reference links.

## Agent guidance
- Preserve package structure `com.example.demo` when editing Java sources.
- Prefer Gradle wrapper commands over system-installed Gradle.
- Keep changes small and testable: update one feature or dependency at a time and run `./gradlew test`.
- This repo is a simple Spring Boot starter app, not a multi-service architecture.
