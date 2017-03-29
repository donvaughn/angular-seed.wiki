If you have an API Server running on a different port, you may want to proxy requests from you application to your api.

You can do this by adding a middleware to browsersync. ([Shortcut](https://browsersync.io/docs/options/#option-proxy))

One way to do this is by installing the _proxy-middleware_.

```bash
npm install proxy-middleware --save-dev
```

Then open the file _tools/config/project.config.ts_.

At the top of the file you include the proxy-middleware by

```javascript
const proxy = require('proxy-middleware');
```

As the default browsersync config is defined in _tools/config/seed.config.ts_ we would extend it in our project specific settings (_tools/config/project.config.ts_):

So, you place it in the project config:

```javascript
 /* Add proxy middlewar */
 this.PROXY_MIDDLEWARE = [
   require('http-proxy-middleware')({ ws: false, target: 'http://localhost:3003' })
 ];
```