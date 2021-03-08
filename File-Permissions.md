

```
file_permission:
    - name: "My File has 775"
      file: "/var/www/my-file.txt"
      expected: "775"
```

```
file_permission:
    - name: "My File has not 775"
      file: "/var/www/my-file.txt"
      not_expected: "775"
```