1. npm install


  ```bash
...
npm install --save primeng
npm install --save primeui
npm install --save font-awesome
...
  ```


2. [Add external font-awesome](https://github.com/mgechev/angular2-seed/wiki/Add-external-fonts)


3. [Add external scripts and styles](https://github.com/mgechev/angular2-seed/wiki/Add-external-scripts-and-styles)
  ```ts
...
      {src: 'primeui/primeui-ng-all.min.css', inject: true},
      {src: 'primeui/primeui-ng-all.min.js', inject: true}
...
  ```
Do you need add font-awesome.min.css to