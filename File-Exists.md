

```
file_exists:
    - name: "SSH Private Key exists"
      file: "/var/www/.ssh/id_rsa"
      expected: 1
```