### Creating your `src/application.yaml` file

After cloning, your folder structure for your application should look something like:
```
 - yaml-http # don't modify this, this is the core server. Unless you really know what you're doing :)
 - package.json
 - index.ts
 - README.md
```

To get started creating your application, create a folder called `src`, this will be the root folder for your application. This web server is a hybrid framework/web server, this will not work the same as a regular web server where you drag and drop files. 

So with that folder created, inside that folder, create a new file called `application.yaml` (**not `.yml`**), and copy this template, I will go through each step according to what each part does. 
```yaml
application:
  controllers:
    - test-service/controller
  repositories:
    - test-service/repository
  resources:
    mysql:
      npm-package: mysql
      auth-type: embedded
      host: 127.0.0.1
      user: root
      password: password
      port: 3306
      schema: yaml_http_test
  migration:
    - test-service/install
server:
  unsecurePort: 80
  securePort: 443
  ssl: 
    key: '' # path to key.pem
    certificate: '' # path to certificate.pem
  
```

This should set your application up. Don't attempt to run it yet as you'll be missing resources. Head over to the next page to continue setting up your application.