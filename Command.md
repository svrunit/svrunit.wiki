Use this assertion type to run any free command and verify its output with your expected value.
This is based on "string contains".

```
commands:
  - name: "Xdebug v3.0.3"
    command: "php -v"
    expected: "with Xdebug v3.0.3"
```

```
commands:
  - name: "Test ABC is not visible"
    command: "php -v"
    not_expected: "abc"
```