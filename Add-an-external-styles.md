In this page we'll show you how you can include the styles from Bootstrap to your project.

1. Install bootstrap.

  ```bash
  npm install bootstrap --save
  ```

2. Declare the `bootstrap.css` file as injectable.

  Inside `./tools/config.ts`, change `DEV_NPM_DEPENDENCIES` and `PROD_NPM_DEPENDENCIES` to add:

  ```ts
   export const *_NPM_DEPENDENCIES = [
      { src: 'systemjs/dist/system-polyfills.js', dest: LIB_DEST },
      //..
      { src: 'bootstrap/dist/css/bootstrap.min.css', inject: true, dest: CSS_DEST },
      // ...
      { src: 'my-library/dist/bundle.js', inject: true, dest: LIB_DEST }
  ];
  ```

Each entry of the `NPM_DEPENDENCIES` should follow this interface:

```ts
interface InjectableDependency {
  src: string;
  inject: string | boolean;
  dest?: string;
}
```

## `src` property

The `src` property of the dependency points out its destination. For instance, in the case of `bootstrap.css`: `bootstrap/dist/css/bootstrap.min.css`. **Note that the path is relative to `node_modules`**.

## `inject` property

In case the value of the `inject` property equals:

- `libs`, the dependency will be injected into the `<!-- libs:js -->` section of the index file.
- `shims`, the dependency will be injected into the `<!-- shims:js -->` section of the index file.
- `true`, then the dependency will be injected in `<!-- inject:css -->` or `<!-- inject:js -->` (depending on its type)