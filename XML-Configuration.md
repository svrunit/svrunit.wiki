
## Basics
The XML Configuration contains all your test suites for your tests.

A single test suite defines where to run a subset of your tests.

This means you can configure a test run for a specific Docker image and ENV variables.

The tests can then be used from either shared test directories or specific ones for your environment.


```
<svrunit setupTime="12">

    <testsuites>

        <testsuite name="Docker Image with PHP 8.0" 
                   dockerImage="mycompany/docker-image:latest" 
                   dockerEnv="PHP_VERSION=8.0,XDEBUG_ENABLED=1">
            <directory>./shared</directory>
            <directory>./php/v8.0</directory>
        </testsuite>

        <testsuite name="Docker Image with PHP 7.4" 
                   dockerImage="mycompany/docker-image:latest" 
                   dockerEnv="PHP_VERSION=7.4,XDEBUG_ENABLED=1">
            <directory>./shared</directory>
            <directory>./php/v7.4</directory>
        </testsuite>

    </testsuites>

</svrunit>
```


## Setup / Teardown
Every test run has a single setup and teardown phase.
If you run tests in Docker images you might want to assign a setup time in seconds. This is the time that SVRUnit will wait before starting your tests. Make sure you plan enought time to have everything ready before your tests get started.


```
<svrunit setupTime="12">

    <testsuites>
          .........
    </testsuites>

</svrunit>
```

## Test Suites

## Docker Image
If you want to create tests for your built Docker images, you can provide the following configuration. In that case SVRUnit will always start a new image before executing your tests.
It will use a name with "svrunit_" prefix. Containers will be automatically removed on teardown.

You can also assign a comma separated lists of special ENV variables that you want to use when starting the image.

```
<testsuite name="My Docker Image, PHP 8.0" 
           dockerImage="mycompany/docker-image:latest" 
           dockerEnv="PHP_VERSION=8.0,XDEBUG_ENABLED=1">
            .....
</testsuite>
```

## Docker Container
If you want to start tests in a running Docker Container, provide these configuration values to let SVRUnit know where to run your tests.

```
<testsuite name="My running Docker Container" 
           dockerContainer="my_app">
            .....
</testsuite>
```

## Local Tests
If you just want to test your local server, simply configure your test suite without any additional information.
This will start all your tests on the executing system.

```
<testsuite name="My local Tests">
            .....
</testsuite>
```
