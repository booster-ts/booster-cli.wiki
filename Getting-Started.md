## Getting started 

You can install the CLI with npm

```sh
$ npm i -g @booster-ts/booster-cli
```

Once installed you can create your first project

```sh
$ boost init ProjectName
```

You can then enter the project create. The CLI will have generated all the files needed.
Inside the project you should have tsconfig.json and a src/ folder
Inside the src/ folder you will find app.ts, this is your app start point. You can now generate new classes.

```sh
boost template ClassName
```

```ts
import injector from './injector';
import ClassName from './ClassName/ClassName.ts'

/** This is the entrypoint */
const main = injector.inject(ClassName)
// You can now start using ClassName
```
