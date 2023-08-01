### A Controller file:
```yaml
controller:
  name: TestController
  endpoints:
    home:
      route: /
      type: spa
      directory: my_website_frontend
      spaConfig:
        hasWebpackServer: true
        port: 3000
        start-dev: npm start

```

So, this endpoint is currently configured to run a `create-react-app` server, and forward the requests to the react-app server, when using this server framework, you can run the create-react-app instance on the server, or simply pass the build directory to the `src` directory. More on this down the wiki.

When defining endpoints, you have the choice of 4 types (as of 01/08/2023):

 - api
 - dynamic
 - static
 - spa

currently dynamic does nothing, I'm currently planning how I'm going to handle these, and how its going to work. However, API is for JSON type responses, non JSON responses are also allowed through the use of custom handlers, static and spa are very similar but differ in 404 handling, SPA's fallback to the index.html file, static websites will fallback to a 404.html file in the root of the website directory.

Routes are also designed for `wildcard` and named `path` variables, on the route, you can specify different types of pathnames:

 - /home - valid
 - /home/* - valid
 - /home/:userId/* - valid
 - /*/users - valid

### Single Page Applications (React,Vue,etc.. Apps)
```yaml
controller:
  name: TestController
  endpoints:
    home:
      route: /
      type: spa
      directory: my_website_frontend
      spaConfig:
        hasWebpackServer: true
        port: 3000
        start-dev: npm start

```

So, we pass a route, as mentioned above, wildcards and path items are allowed. The next part is setting the type to `spa`, this tells the server that your endpoint is a single page application. You also need to set the directory in which your SPA resides, this needs to be in the inside of the `src` directory, for instance with `create-react-app` run `npm run build` then copy the contents of the build directory to (in this case) src/my_website_frontend directory.

Now for the SPA config, the SPA config tells the server how to launch the development server, although the functionality to do this doesn't exist yet. I'm hoping to take as many steps out of setup as possible.

### Static Websites
If you've rendered a static website, and simply want to host it, use this example below:
```yaml
controller:
  name: TestController
  endpoints:
    home:
      route: /
      type: static
      directory: my_website_frontend
```

This will serve your static website specifically from `src/my_website_frontend`

### API controllers
I've focused more attention at these types of controllers, as this is the part of development I like to keep simple. 

Below is an example controller:
```yaml
controller:
  name: TestController
  endpoints:
    home:
      preAuthorize: test-service/authorisers/auth.ts # preAuthorize is optional
      route: /
      type: api 
      action: test-service/actions/home.ts
```

#### Pre Authorize
Here, there's a preAuthorize property, this points to a TS/JS file in your src directory. This needs to return a Promise<boolean>, true for can access, false for no access. I'll be passing many resources to the functions defined here, such as access to resources, cookies, sessions etc..

```typescriot
export default (resources:[TBC]) : Promise<boolean> => {

}
```

#### Action
An action can either be:

```yaml
action: RepositoryName::Method
arguments: 
   var1: hello world
```

or

```yaml
action: test-service/actions/home.ts
```

With this you can build up a good API using nothing but YAML.

