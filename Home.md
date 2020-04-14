## Configuration

### Run on lando

```yaml
name: picker-tongue
recipe: lamp
config:
  webroot: wordpress-develop/build
  database: mysql:5.7
```

```bash
lando php vendor/bin/phpunit --configuration=picker-tongue-v2/phpunit.xml
```