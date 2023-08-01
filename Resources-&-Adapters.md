### Preview
Below is an example of how to setup MySQL on your application, in the `src/application.yaml` file.
```yaml
application:
  resources:
    mysql:
      npm-package: mysql # if not found, will run npm install ${package-name}
      auth-type: embedded # embedded means the auth details are stored in this object, else stored in environment variables
      host: 127.0.0.1
      user: root
      password: password
      port: 3306
      schema: yaml_http_test
```

These resources are data sources, you can add custom data sources (See further down the wiki), however MySQL as is common, is already built in the codebase, I will be adding Postgres and some extra database connectors.

### Creating a custom Database Connection

use the below as a template, save these custom database adapters in the `src/yaml-http/adapters/db` directory, if it doesn't exist. Create it, then save this file as `customdbadapter.ts`
```typescript
import { DataSource } from '../../../../yaml-http/core/appstate/data-source'
import { MigrationColumn, MigrationTable } from '../../../../yaml-http/core/migration'
import { ResourcePool } from '../../../../yaml-http/core/resource-pool'

export default class CustomDbAdapter implements DataSource {
    
    connect(host: string, user: string, password: string, database: string, port?:number): Promise<DataSource> {
        return new Promise((resolve , reject) => {
            
        })
    }
    disconnect(): Promise<DataSource> {
        return new Promise((resolve) => {
            
            resolve(this)
        })
    }
    install(tableName:string, structure: MigrationTable): Promise<boolean> {
        
    }
    query(query: string , binds: Record<string, any> | undefined = {}): Promise<Record<string, any>[]> {
        return new Promise<Record<string, any>[]>((resolve , reject) => {
           
        })
    }

}
```

Once you've saved this, goto your `src/application.yaml` file and add this as such:
```yaml
application:
  resources:
    customdbadapter:
      npm-package: postgres # if not found, will run npm install ${package-name} # the NPM package to adapt
      auth-type: embedded # embedded means the auth details are stored in this object, else stored in environment variables
      host: 127.0.0.1
      user: root
      password: password
      port: 3306
      schema: yaml_http_test
```

You can now use this resource in your repositories, as well as in custom handlers/authorisers