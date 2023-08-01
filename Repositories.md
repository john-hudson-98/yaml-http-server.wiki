### Registering repositories
```yaml
application:
  repositories:
    - test-service/repository # this needs to be a directory containing YAML files, not a YAML file.
```

Similar to controllers, repositories are relatively simple to create, first your register the directories where your repositories exist.

Here is an example repository:
```yaml
repository:
  name: TestRepository
  methods:
    databases:
      resource: mysql
      query: SHOW DATABASES
```

So, above is a repository, containing 1 method. `TestRepository::databases`, this uses the mysql resource, and executes a query, then returns the result. This passes the result of the query, back to the caller, in most cases the controller. 

A repository can have many methods
```yaml
repository:
  name: TestRepository
  methods:
    databases:
      resource: mysql
      query: SHOW DATABASES
    tablesInInformationSchema:
      resource: mysql
      query: SHOW TABLES IN INFORMATION_SCHEMA
```

Arguments can also be passed to methods:
```yaml
repository:
  name: TestRepository
  methods:
    databases:
      resource: mysql
      query: SELECT DISTINCT(TABLE_CATALOG) AS db FROM INFORMATION_SCHEMA.TABLES WHERE table_name = :table
      arguments:
         table: string
```

Then when calling from a controller, simply use:
```yaml
controller:
  name: TestController
  endpoints:
    home:
      route: /
      type: api
      action: TestRepository::databases
      arguments:
        table: users
```