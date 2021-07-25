On package.json we can add to start and the build script `NG_PERSISTENT_BUILD_CACHE=1`
```
"scripts": {
  "start": "NG_PERSISTENT_BUILD_CACHE=1 ng serve",
  "build": "NG_PERSISTENT_BUILD_CACHE=1 ng build",
}
```
