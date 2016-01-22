In this page we'll show you how you can include the styles from Bootstrap to your project.

1. Install bootstrap.

  ```bash
  npm install boootstrap --save
  ```

2. Declare the `bootstrap.css` file as injectable.

  Inside `./tools/config.ts`, change `NPM_DEPENDENCIES` to:

  ```ts
   export const NPM_DEPENDENCIES = [
      { src: 'systemjs/dist/system-polyfills.js', dest: LIB_DEST },
      //..
      { src: 'bootstrap/dist/css/bootstrap.min.css', inject: true, dest: CSS_DEST },
      // ...
      { src: 'my-library/dist/bundle.js', inject: true, dest: LIB_DEST }
  ];
  ```