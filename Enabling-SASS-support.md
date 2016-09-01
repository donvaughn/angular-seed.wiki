# Enabling SASS support

This guide describes how to enable the SASS support.

## How to enable SASS support

1. Rename **all** of your `*.css` files to `*.scss`. 
  * If you are using MacOS, install rename with [homebrew](http://brew.sh/) (`brew install rename`)
  * `cd src`
  * `find . -name "*.css" -exec rename 's/\.css$/.scss/' '{}' \;`. All *css* files in the current folder will be renamed to *scss* recursively
  * `find . -name "*.css" -exec rm '{}' \;`. All .css files will be deleted
 
2. Set the `ENABLE_SCSS` config value to `true` during a `build` or `serve` task:
  * `$ npm start -- --scss`
  * `$ npm run build.[dev|e2e|prod|test] -- --scss`
  * `$ npm run serve.[dev|e2e|prod|test] -- --scss`

For a permanent enablement, set the `ENABLE_SCSS` config value to `true` in either `seed.config.ts` or `project.config.ts` (*Note* Currently there is still an issue when overriding through `project.config.ts` https://github.com/mgechev/angular2-seed/issues/954 so at that point it is preferable to set the config value within `seed.config.ts`)