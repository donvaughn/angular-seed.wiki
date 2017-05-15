1) Define a destination directory e.g. in `/tools/config/seed.config.ts`

```ts
WAR_DEST = `${this.DIST_DIR}/`;
```

2) Create a task in `/tasks/project/build.war.ts`:

```ts
import * as gulp from 'gulp';

var war = require('gulp-war');
var zip = require('gulp-zip');

import {
    APP_DEST, WAR_DEST
} from '../../config';

export = () => {

    return gulp.src(APP_DEST + '/**')
        .pipe(war({
            welcome: 'index.html',
            displayName: 'THE NAME OF MY APPLICATION',
        }))
        .pipe(zip('theNameOfMyApplication.war'))
        .pipe(gulp.dest(WAR_DEST));
};
```
3) Add in gulpfile.ts your new task `'build.war'` e.g. in `'build.prod'` before `done`

[Source](https://github.com/mgechev/angular2-seed/issues/1316#issuecomment-246301392).