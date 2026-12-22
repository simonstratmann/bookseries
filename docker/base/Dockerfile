# Base image for the Jib build (see jib-maven-plugin in pom.xml).
# Jib cannot install packages, so curl (needed for container healthchecks) is added here.
FROM azul/zulu-openjdk:17-jre-headless
RUN apt-get update \
    && apt-get install -y --no-install-recommends curl \
    && rm -rf /var/lib/apt/lists/*
