IN PROGRESS



## Installation

```
curl -O http://www.svrunit.com/downloads/svrunit.zip
unzip -o svrunit.zip
rm -f svrunit.zip
```


## XML Test Suites

```
<svrunit setupTime="12">

    <testsuites>

        <testsuite name="Docker Image with PHP 8.0" 
                   dockerImage="mycompany/docker-image:latest" 
                   dockerEnv="PHP_VERSION=8.0,XDEBUG_ENABLED=1">
            <directory>./tests</directory>
        </testsuite>

    </testsuites>

</svrunit>
```

## Assertions

### Commands
Use this assertion type to run any free command and verify its output with your expected value.
This is based on "string contains".

```
commands:
  - name: "Xdebug v3.0.3"
    command: "php -v"
    expected: "with Xdebug v3.0.3"
```