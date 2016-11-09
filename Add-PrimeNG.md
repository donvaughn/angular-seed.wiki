PrimeNG is a collection of rich UI components for Angular 2. PrimeNG is a sibling of the popular JavaServer Faces Component Suite, PrimeFaces.

1. Add the NPM packages

 ```bash
 npm install --save primeng
 npm install --save font-awesome
 ```

2. [Add external font-awesome](https://github.com/mgechev/angular2-seed/wiki/Add-external-fonts)

 Configure FontAwesome with the below paths.

 See [this](https://github.com/mgechev/angular2-seed/wiki/Add-external-fonts) for a guide on how to add external fonts.

 ````ts
 FONTS_DEST = `${this.APP_DEST}/font-awesome/fonts`;

 FONTS_SRC = ['node_modules/font-awesome/fonts/**'];
 ````

3. [Add external scripts and styles](https://github.com/mgechev/angular2-seed/wiki/Add-external-scripts-and-styles)

 Replace `<theme-name>` with whatever theme from PrimeNG you want to use. See [this](https://github.com/mgechev/angular2-seed/wiki/Add-external-scripts-and-styles) for a guide on how to add external scripts and styles.

 ```ts
 { src: 'primeng/resources/primeng.min.css', inject: true },
 { src: 'primeng/resources/themes/<theme-name>/theme.css', inject: true },
 { src: 'font-awesome/css/font-awesome.min.css', inject: true },
 ```

4. SystemJS config for the `dev` environment

 Modify `SYSTEM_CONFIG_DEV` in `seed.config.ts` adding this:
 ```ts
 ...
 protected SYSTEM_CONFIG_DEV: any = {
 ...
 paths: {
   ...
   'primeng': `${this.APP_BASE}node_modules/primeng`,
   ...
 }
 ...
 ```