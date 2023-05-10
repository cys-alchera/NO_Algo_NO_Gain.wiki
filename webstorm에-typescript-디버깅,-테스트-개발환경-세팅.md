### install webstorm plugin 
- Plugins > search: Run Configuration for TypeScript > install

### cmd
1. npm download

```shell
brew install npm
```

2. install typescript / jest package

global install typescript
```shell
npm install -g typescirpt
```

```shell
npm install --save-dev ts-node
npm install --save-dev babel-jest jest @types/jest ts-jest
```

3. create `typeconfig.json`
```shell
tsc --init (typeconfig.json)
```

When running debug, the following error does not occur.
```
ts-jest[config] (WARN) message TS151001: If you have issues related to imports, you should consider setting `esModuleInterop` to `true` in your TypeScript configuration file (usually `tsconfig.json`). See https://blogs.msdn.microsoft.com/typescript/2018/01/31/announcing-typescript-2-7/#easier-ecmascript-module-interoperability for more information.
```

4. Add the jest configuration to your `package.json`
```json
"jest": {
"transform": {
    "^.+\\.tsx?$": "ts-jest",
    "^.+\\.jsx?$": "babel-jest"
  }
}
```

5. click Run button(green triangle) </br>

![image](https://github.com/cys-alchera/NO_Algo_NO_Gain/assets/93898970/62bcd90c-6f1b-4dc6-8307-4fd43246d2db)

result: </br>

![image](https://github.com/cys-alchera/NO_Algo_NO_Gain/assets/93898970/8c04ee33-af58-478c-ae67-1ee665615483)


