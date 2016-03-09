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

3. Add SASS task at `./tools/tasks/project/build.sass.src.ts`:

  ```ts
  import * as gulp from 'gulp';
  import * as gulpLoadPlugins from 'gulp-load-plugins';
  import {join} from 'path';
  import {APP_SRC} from '../../config';
  const plugins = <any>gulpLoadPlugins();
  
  export = () => {
    return gulp.src(join(APP_SRC, '**', '*.scss'))
      .pipe(plugins.sass().on('error', plugins.sass.logError))
      .pipe(gulp.dest(APP_SRC));
  }

  ```

4. Add `build.sass.src` as a sub-task to every task that reads styles, like so:

  ```ts
  // gulpfile.ts
  ...
  // --------------
  // Build dev.
  gulp.task('build.dev', done =>
    runSequence('clean.dist',
        'tslint',
        // New sub-task
        'build.sass.src',
        // ---
        'build.assets.dev',
        'build.js.dev',
        'build.index',
        done));
  ...

  ```
5. You will also need to exclude `.scss` files from your production build:

```ts
// seed/build.assets.prod.ts
...
export = () => {
  return gulp.src([
      join(APP_SRC, '**'),
      '!' + join(APP_SRC, '**', '*.ts'),
      '!' + join(APP_SRC, '**', '*.css'),
      // Exclude "scss" files
      '!' + join(APP_SRC, '**', '*.scss'),
      // ---
      '!' + join(APP_SRC, '**', '*.html'),
      '!' + join(ASSETS_SRC, '**', '*.js')
    ])
    .pipe(onlyDirs(es))
    .pipe(gulp.dest(APP_DEST));
}

```

This setup will generate your '.css' files in your src folder.