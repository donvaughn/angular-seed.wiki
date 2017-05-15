If you have an API Server running on a different port, you may want to proxy requests from you application to your api.

You can do this by adding a middleware such as [http-proxy-middleware](https://www.npmjs.com/package/http-proxy-middleware).

To use http-proxy-middleware, you'll first need to install it:

```bash
npm install http-proxy-middleware --save-dev
```

Then open the file _tools/config/project.config.ts_.

As the default browsersync config is defined in _tools/config/seed.config.ts_ we would extend it in our project specific settings (_tools/config/project.config.ts_):

Override the PROXY_MIDDLEWARE configuration variable.
The example below will proxy all routes that begin with '/api' to a web api server running on port 5000:

```javascript
 /* Add proxy middleware */
 this.PROXY_MIDDLEWARE = [
   require('http-proxy-middleware')('/api', { ws: false, target: 'http://localhost:5000' })
 ];
```

The [http-proxy-middleware project](https://github.com/chimurai/http-proxy-middleware) has more [examples](https://github.com/chimurai/http-proxy-middleware/blob/master/examples/browser-sync/index.js) of how to use it with browsersync.