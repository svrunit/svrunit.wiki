Use this assertion type to run any free command and verify its output with your expected value.

This is based on "string contains" assertions.


### Expecting

Use this type of assertion to verify against an expected output of the command.

```
commands:
  - name: "Xdebug v3.0.3"
    command: "php -v"
    expected: "with Xdebug v3.0.3"
```


### Not Expecting

Use this type if you do not want your output to show the provided value.

```
commands:
  - name: "Test ABC is not visible"
    command: "php -v"
    not_expected: "abc"
```