This page shows how to integrate angularfire2 (angularfire2@2.0.0-beta.2 & firebase@3.1.0) into the seed.

1) Install angularfire2 and firebase:

```bash
npm install --save angularfire2 firebase @types/request @types/firebase
```

2) Declare the types for the dependencies in `src/client/tsconfig.json`:

```json
"types": [
  "firebase",
  "angularfire2",
  "core-js",
  "express",
  "jasmine",
  "node",
  "protractor",
  "systemjs"
]
```

```bash
typings install file:node_modules/angularfire2/firebase3.d.ts --save --global
```

3) In `tools/config/project.config.ts`, inside the ProjectConfig constructor:

```ts
constructor() {

    this.SYSTEM_CONFIG_DEV.paths['firebase'] =
      `${this.APP_BASE}node_modules/firebase/firebase`;

    this.SYSTEM_BUILDER_CONFIG.packages['firebase'] = {
        main: 'firebase.js',
        defaultExtension : 'js'
    };

```

4) Use angularfire2!

```ts
import { FIREBASE_PROVIDERS, defaultFirebase } from 'angularfire2';

/* other imports/code */

bootstrap(AppComponent, [
  FIREBASE_PROVIDERS,
  defaultFirebase({
    apiKey: '<->',
    authDomain: '<->',
    databaseURL: '<->',
    storageBucket: '<->',
  })
]);
```