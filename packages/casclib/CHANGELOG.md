# Changelog

## [2.0.0](https://github.com/MrMoonKr/casclib-stormlib-monorepo/compare/casclib/v1.0.0...casclib/v2.0.0) (2026-12-26)


### ⚠ BREAKING CHANGES

* Updated CLI format
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency

### Features

* add bindings and index files for StormLib and CascLib with necessary interfaces and methods ([54a3995](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/54a3995450b70d890fbd77c919bc6b1870cbff19))
* add initial dummy test for online storage functionality ([bcd0adf](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/bcd0adff09e4e2a2679e2860e1c725e84fd2fa36))
* add node-addon-api dependency to devDependencies in casclib and stormlib ([7bfaee4](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/7bfaee4fb5d8e61f554d7afabd092c002e5ba07a))
* add online storage support, file info retrieval, and additional file operations in CascLib ([14a591f](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/14a591f417f3e29cb10b05b1c3a1fca5ccfdf8b8))
* add online storage test cases for various game modules in casclib ([#1](https://github.com/MrMoonKr/casclib-stormlib-monorepo/issues/1)) ([90064de](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/90064dee5feceb69a91844091107c4195b171ed8))
* add repository field to package.json for casclib and stormlib ([02d4410](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/02d4410ee43333cbc35170b69f856ebc547488cd))
* Added npx CLI ([d7d56d1](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/d7d56d15191163a4aa6d17e879de5b8c332f24c0))
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency ([9114692](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/91146920529fbac7e05aa7dc45f91ba4ce327d12))
* bump version to 0.0.0-dev.1 for casclib and stormlib ([ab20d09](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/ab20d092e3404f88a94fbda334588ed64825c89c))
* bump version to 0.0.0-dev.2 for casclib and stormlib ([e1a9941](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/e1a99411218d4c823a468f1dc0a69af364767527))
* Enhance README and TypeScript documentation for online CASC storage usage ([cc74b0f](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/cc74b0f2148be14fd1488731af3aafead4e1c89b))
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
* Update naming convention for casclib ([f12b612](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/f12b612e5fca9c1e89b4eb5851631c86b519df3d))
* update test coverage script to output results in report.json format ([e03964d](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/e03964d8f95742816685b81eb2c9735a95855fbe))
* Updated CascLib Test & method convention ([f955531](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/f955531f4eb85be047cff9352e45a413898ee6ed))
* Updated CLI format ([6e90071](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/6e9007195260ce75685ec5ca2e1c2fd1ac9d67ec))


### Bug Fixes

* **casclib:** add workaround for missing LPDWORD typedef on non-Windows platforms ([870b3c6](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/870b3c67015d26d9c5e3090afb4f29b6f737805f))
* **casclib:** remove workaround for LPDWORD typedef on non-Windows platforms ([4ecd172](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/4ecd172aee817402b4c2b0cb415d9a5645b38359))
* fix build ([96eff91](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/96eff91511d40d1f0c81a1af2b48e91428ad39b8))
* security pass ([1100f30](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/1100f30022b239f799cb5823cd4a72b0ea24551f))
* update file paths in README examples for accuracy ([7834a58](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/7834a58c4cb416b9e170af568d99d97181701d52))
* update rebuild script to use node-gyp-build and adjust tsconfig settings ([6c5b018](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/6c5b018e3d43456997114ec20a76cfcae60c1eb0))
* validate encryption key length in AddEncryptionKey method ([6b63fbd](https://github.com/MrMoonKr/casclib-stormlib-monorepo/commit/6b63fbd989f4c21d586e5558226b2fbf38567c85))

## [1.0.0](https://github.com/jamiephan/casclib-stormlib-monorepo/compare/casclib/v0.4.0...casclib/v1.0.0) (2026-12-19)


### ⚠ BREAKING CHANGES

* Updated CLI format
* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency

### Features

* BREAKING: Restructure API format, removed instance methods and 64 bit methods, updated function signatures and better handle on concurrency ([9114692](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/91146920529fbac7e05aa7dc45f91ba4ce327d12))
* Moved thirdparty lib into its own folder, GH action test only validate on the single package for the change ([b305ab0](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/b305ab0f83061e64e8ecc5127f761ce876653f54))
* require Node 26 LTS, migrate tests to Vitest, TypeScript 7.1.2, commander 15 ([95fe7f1](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/95fe7f1425efd44ebd20ff630e423075c73f74c1))
* Support alpine/musl build target and prebuild ([ef20a73](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/ef20a73bc2c3f293151e1b7b951144b4bcf9bdac))
* Updated CLI format ([6e90071](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/6e9007195260ce75685ec5ca2e1c2fd1ac9d67ec))


### Bug Fixes

* security pass ([1100f30](https://github.com/jamiephan/casclib-stormlib-monorepo/commit/1100f30022b239f799cb5823cd4a72b0ea24551f))
