## From scratch

This is a Frida TypeScript module, so it follows any other TypeScript (`npm`) project:

```
playground
├── index.ts
├── package.json
└── tsconfig.json
```

This is how it should looke like:

**index.ts** \
This is where you write the code. More info [here](#initialization).

```ts
import "frida-il2cpp-bridge";

Il2Cpp.perform(() => {
    // code here
});
```

**packages.json** \
This is where you can declare scripts (commands to execute) and dependencies. \
`frida-compile` packs and transpile a multi file project with its dependencies into a single plain JavaScript file
(its name is `_.js` here). \
Learn more about `packages.json` [here](https://docs.npmjs.com/cli/v7/configuring-npm/package-json).

```json
{
  "name": "playground",
  "main": "index.ts",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": {
    "build": "frida-compile -o _.js -w index.ts",
    "attach": "run() { frida -U \"$1\" -l _.js --runtime=v8; }; run",
    "spawn": "run() { frida -U -f \"$1\" -l _.js --no-pause --runtime=v8; }; run",
    "app0-spawn": "npm run spawn com.example.application0",
    "app1": "npm run \"Application1 Name\"",
    "app1-spawn": "npm run spawn com.example.application1"
  },
  "devDependencies": {
    "@types/frida-gum": "^18.3.1",
    "frida-compile": "^16.2.1",
    "frida-il2cpp-bridge": "*"
  }
}
```

**tsconfig.json** \
You can just copy and paste this. \
Learn more about `tsconfig.json` [here](https://www.typescriptlang.org/docs/handbook/tsconfig-json.html).

```json
{
  "compilerOptions": {
    "target": "esnext",
    "lib": [ "es2022" ],
    "experimentalDecorators": true,
    "module": "esnext",
    "allowJs": false,
    "noEmit": false,
    "esModuleInterop": false,
    "moduleResolution": "nodenext",
    "strict": true,
    "sourceMap": true
  },
  "files": [ "index.ts" ]
}
```

## Integration

If you just want to add this module to an already existing project:

```shell script
$ npm install --save-dev frida-il2cpp-bridge
```

You need to add `"moduleResolution": "node"` or in your `tsconfig.json` under `compilerOptions`.