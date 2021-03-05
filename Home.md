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