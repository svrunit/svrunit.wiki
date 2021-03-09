This assertion helps you to quickly identify if a PHP Ini value has a certain value.

### Expecting

This type checks that the expected value is being used in the PHP ini settings.

```
php_ini:
    - name: "Memory Limit is unlimited"
      setting: "memory_limit"
      value: "-1"
```

### Not Expecting

Use this type to ensure that the value is something else than the provided expected value.

```
php_ini:
    - name: "Memory Limit is not unlimited"
      setting: "memory_limit"
      not_value: "-1"
```

