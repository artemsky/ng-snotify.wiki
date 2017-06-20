###### This is the fast guide how to run development

- `cd src`
- `npm link`
- `cd ..`
- `npm link ng-snotify`
- Run component build:watch `npm run build:watch`
- Run example app `ng serve --open`
- open `localhost:4200` in your browser
- go to `./src`
- Start developing!

In the end you should re-link lib to the `dist` folder, and test

- `npm run build`
- `cd src`
- `npm unlink`
- `cd ../dist`
` `npm link`
- `cd ..`
- `npm link ng-snotify`
- Test with compiled version of lib `ng serve --open`
- Be sure you pass `npm run lint`
- Make a pull request