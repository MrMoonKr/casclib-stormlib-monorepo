# Changelog

## [2.0.0](https://github.com/MrMoonKr/casclib-stormlib-monorepo/compare/stormlib/v1.0.0...stormlib/v2.0.0) (2026-12-26)


### ⚠ BREAKING CHANGES

* Updated CLI format
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency

### Features

* add bindings and index files for StormLib and CascLib with necessary interfaces and methods ([54a3995](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/54a3995450b70d890fbd77c919bc6b1870cbff19))
* add initial dummy test  for stormlib ([30586b1](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/30586b187a14bbe2e4a00dea4fec569c390e5392))
* add node-addon-api dependency to devDependencies in casclib and stormlib ([7bfaee4](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/7bfaee4fb5d8e61f554d7afabd092c002e5ba07a))
* add repository field to package.json for casclib and stormlib ([02d4410](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/02d4410ee43333cbc35170b69f856ebc547488cd))
* Added npx CLI ([d7d56d1](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/d7d56d15191163a4aa6d17e879de5b8c332f24c0))
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency ([9114692](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/91146920529fbac7e05aa7dc45f91ba4ce327d12))
* bump version to 0.0.0-dev.1 for casclib and stormlib ([ab20d09](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/ab20d092e3404f88a94fbda334588ed64825c89c))
* bump version to 0.0.0-dev.2 for casclib and stormlib ([e1a9941](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/e1a99411218d4c823a468f1dc0a69af364767527))
* enhance test coverage configuration for casclib and stormlib ([38be674](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/38be6743f9f3d26fdcb8e977f7cf975538424266))
* Init project ([4aadc80](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/4aadc80af4796bbe3fa34b7dccfb6d953ab6e863))
* move node-addon-api dependency to dependencies in casclib and stormlib ([ff169d4](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/ff169d4c560523646efdfac346f466e9db3d1e8c))
* Moved thirdparty lib into its own folder, GH action test only validate on the single package for the change ([b305ab0](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/b305ab0f83061e64e8ecc5127f761ce876653f54))
* rename bindings to improve clarity and consistency in StormLib API ([0ac4e17](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/0ac4e175788419208c8fccbe79cfc9067d2d8e34))
* require Node 26 LTS, migrate tests to Vitest, TypeScript 7.1.2, commander 15 ([95fe7f1](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/95fe7f1425efd44ebd20ff630e423075c73f74c1))
* simplify test coverage script in package.json for casclib and stormlib ([11babd5](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/11babd5df3ae31aa748a0947a92cb264ea2a66d5))
* Support alpine/musl build target and prebuild ([ef20a73](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/ef20a73bc2c3f293151e1b7b951144b4bcf9bdac))
* Update deploy script add back windows. Temp remove problematic TCs ([bc73faf](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/bc73faf89f8c2a2320df2f84a670e58d7fdc3646))
* update documentation to reflect removal of macOS support in various components ([20bbfe9](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/20bbfe97e5d3869d034205163f4d4a790753acfe))
* update StormLib bindings to use exact naming conventions from StormLib.h ([9142cdc](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/9142cdc36a23ad53520b5d5b9459a8d8949d9c7a))
* update test coverage script to output results in report.json format ([e03964d](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/e03964d8f95742816685b81eb2c9735a95855fbe))
* Updated CLI format ([6e90071](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/6e9007195260ce75685ec5ca2e1c2fd1ac9d67ec))
* Updated latest stormlib/casclib upstream ([fa915d2](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/fa915d2f7eebcdf1bb3d15dd175b5e97838b2879))
* Updated Stormlib Test & method convention ([2d845df](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/2d845dfb99a529a83af26d3fba76d1f4a5ddf4f4))


### Bug Fixes

* fix build ([96eff91](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/96eff91511d40d1f0c81a1af2b48e91428ad39b8))
* security pass ([1100f30](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/1100f30022b239f799cb5823cd4a72b0ea24551f))
* update rebuild script to use node-gyp-build and adjust tsconfig settings ([6c5b018](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/6c5b018e3d43456997114ec20a76cfcae60c1eb0))

## [1.0.0](https://github.com/jamiephan/casclib-stormlib-monorepo/compare/stormlib/v0.4.0...stormlib/v1.0.0) (2026-12-19)


### ⚠ BREAKING CHANGES

* Updated CLI format
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency

### Features

* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency ([9114692](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/91146920529fbac7e05aa7dc45f91ba4ce327d12))
* Moved thirdparty lib into its own folder, GH action test only validate on the single package for the change ([b305ab0](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/b305ab0f83061e64e8ecc5127f761ce876653f54))
* require Node 26 LTS, migrate tests to Vitest, TypeScript 7.1.2, commander 15 ([95fe7f1](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/95fe7f1425efd44ebd20ff630e423075c73f74c1))
* Support alpine/musl build target and prebuild ([ef20a73](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/ef20a73bc2c3f293151e1b7b951144b4bcf9bdac))
* Updated CLI format ([6e90071](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/6e9007195260ce75685ec5ca2e1c2fd1ac9d67ec))
* Updated latest stormlib/casclib upstream ([fa915d2](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/fa915d2f7eebcdf1bb3d15dd175b5e97838b2879))


### Bug Fixes

* security pass ([1100f30](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/1100f30022b239f799cb5823cd4a72b0ea24551f))
