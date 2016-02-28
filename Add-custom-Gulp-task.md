In this example we are going to add SASS support to the seed's dev build:

1. Install `gulp-sass` as dependency:

  ```bash
  npm install gulp-sass --save-dev
  ```

2. Add type definitions:

  ```bash
  # Note: typings MUST be installed as global
  typings install --ambient gulp-sass --save
  ```
  or with your local typings
  ```bash
  cd node_modules/.bin/
  typings install --ambient gulp-sass --save
  cd ../..
  ```

3. Add SASS task at `./tools/tasks/build.sass.dev.ts`:

  ```ts
  import {join} from 'path';
  import {APP_SRC, APP_DEST} from '../config';

  export = function buildSassDev(gulp, plugins, option) {
    return function () {
      return gulp.src(join(APP_SRC, '**', '*.scss'))
        .pipe(plugins.sass().on('error', plugins.sass.logError))
        .pipe(gulp.dest(APP_DEST));
    };
  }
  ```

4. Add `build.sass.dev` to your dev pipeline:

  ```ts
  // gulpfile.ts
  ...
  // --------------
  // Build dev.
  gulp.task('build.dev', done =>
    runSequence('clean.dist',
        'tslint',
        // New task
        'build.sass.dev',
        // ---
        'build.assets.dev',
        'build.js.dev',
        'build.index',
        done));
  ...

  ```

5. Modify `build.assets.dev.ts` to skip copying `.scss` files:

```ts
...
export = function buildAssetsDev(gulp, plugins) {
  return function () {
    return gulp.src([
        join(APP_SRC, '**'),
        '!' + join(APP_SRC, '**', '*.ts'),
        // Don't copy '.scss' files
        '!' + join(APP_SRC, '**', '*.scss')
        // ---
      ])
      .pipe(gulp.dest(APP_DEST));
  };
}
```