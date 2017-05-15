Angular Seed supports multiple applications with shared codebase! The default application which by default goes with the seed resides in `src/client/app`. For another application, called "todo", which uses the code from "app" use:

1. Create a directory called "todo" in `src/client`.
2. In "todo" directly reference files located in "app". For instance, in order to use the shared module use:

  ```ts
  // src/client/todo/app.module.ts
  import { NgModule } from '@angular/core';
  import { SharedModule } from '../app/shared/shared.module';

  @NgModule({
    imports: [SharedModules.forRoot()],
    // ...
  })
  ```

3. In order to start your application in development mode use:

  ```shell
  npm start -- --app todo
  ```

4. In order to build your application for production:

  ```shell
  # AoT disabled
  npm run build.prod -- --app todo

  # AoT enabled
  npm run build.prod.exp -- --app todo
  ```

For the production build, **ONLY** the used by the app "todo" files will be included in the `app.js` bundle.

**Note**: If you have to override SystemJS Builder's config in `project.config.ts` make sure that you declare paths for each project (for more information take a look at `tools/config/seed.config.ts`).